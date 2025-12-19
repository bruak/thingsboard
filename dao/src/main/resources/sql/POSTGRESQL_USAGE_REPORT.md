# ThingsBoard PostgreSQL Kullanım Raporu

Bu rapor, ThingsBoard sunucusunun PostgreSQL’i nasıl kullandığını, hangi tabloların hangi amaçlarla işlendiğini ve şema oluşturma sürecini özetler. Başlıca referans dosyaları: `dao/src/main/resources/sql/schema-*.sql`, `application/src/main/java/org/thingsboard/server/service/install/*SchemaService.java`, `dao/src/main/java/org/thingsboard/server/dao/ThingsboardPostgreSQLDialect.java` ve `application/src/main/resources/thingsboard.yml`.

## Genel Mimari
- Varsayılan SQL kurulumunda tüm varlık verisi (tenant, kullanıcı, cihaz, dashboard vb.) PostgreSQL’de tutulur.
- Zaman serisi için iki mod vardır:
  - **standard PostgreSQL**: `schema-ts-psql.sql` ile aralığa göre bölümlenebilir (`PARTITION BY RANGE(ts)`) `ts_kv`.
  - **TimescaleDB**: `schema-timescale.sql` + `create_hypertable` (bkz. `TimescaleTsDatabaseSchemaService`). Böylece `ts_kv` hypertable olur ve dilim süresi `sql.timescale.chunk_time_interval` ile ayarlanır.
- Docker `.env` örneklerinde `DATABASE=postgres` veya `hybrid` seçimiyle yalnız PostgreSQL ya da PostgreSQL + Cassandra zaman serisi kombinasyonu yapılabilir.

## Şema Oluşturma Akışı
- Kurulum profili (`spring.profiles.active=install`) `SqlAbstractDatabaseSchemaService` türevlerini çalıştırır:
  - **Varlık şeması**: `SqlEntityDatabaseSchemaService` sırayla `schema-entities.sql`, `schema-entities-idx.sql`, PostgreSQL’e özgü ek indeksleri (`schema-entities-idx-psql-addon.sql`) ve sonrasında `schema-views.sql` + `schema-functions.sql`’i uygular. `device_info_view`, `createOrUpdateDeviceInfoView` ile seçilen kaynaktan yeniden oluşturulur.
  - **Zaman serisi şeması**: `SqlTsDatabaseSchemaService` `schema-ts-psql.sql`’i yükler, ardından varsayılan bölüm olarak `ts_kv_indefinite` partition’ını oluşturur. Timescale varyantı aynı dosyayı çalıştırıp ek olarak hypertable yaratır.
  - **Son değer tablosu**: `schema-ts-latest-psql.sql` `ts_kv_latest` tablosunu ve `ts_kv_latest_version_seq` sırasını kurar (Timescale betiği de aynı yapıyı içerir).
- Sorgular doğrudan JDBC üzerinden çalıştırılır; SQL dosyalarının yolu `install/data/sql` altından okunur (bkz. `InstallScripts`).

## Temel Tablolar ve Roller
- **Sistem ve yapılandırma**: `tb_schema_settings`, `admin_settings`, `api_usage_state`, `api_key`.
- **Çok kiracılık ve kullanıcı**: `tenant`, `tenant_profile` (JSONB profil verisi), `customer`, `tb_user`, `user_credentials`, `user_auth_settings`, `user_settings`, `domain`, `mobile_app`, `mobile_app_bundle`, OAuth2 istemci ve bundle eşleştirmeleri.
- **Cihaz/varlık modeli**: `device`, `device_profile`, `device_credentials`, `asset`, `asset_profile`, `entity_view`, `edge`, `edge_event`, `rpc` (cihaz RPC kuyruk kayıtları).
- **Kural motoru ve kuyruklar**: `rule_chain`, `rule_node`, `rule_node_state`, `queue`, `queue_stats`, `rule_node_debug_event`, `rule_chain_debug_event`, `stats_event`, `lc_event`, `error_event`, `cf_debug_event`, `component_descriptor` (Node tanımları).
- **Alarm ve bildirim**: `alarm`, `alarm_comment`, `entity_alarm`, `alarm_types`, `notification_target`, `notification_template`, `notification_rule`, `notification_request`, `notification`.
- **Kaynak/OTA/işler**: `ota_package` (binary içerik `oid` sütununda tutulur), `resource`, `job`, `ai_model`, `calculated_field`, `qr_code_settings`.
- **Dashboard ve widget ekosistemi**: `dashboard`, `widget_type`, `widgets_bundle`, `widgets_bundle_widget`.
- **İlişkiler**: `relation` tablosu `from_id/from_type` ➜ `to_id/to_type` yönlü graf ilişkilerini `relation_type_group` ve `relation_type` ile saklar; sorgular genellikle kiracı veya varlık bağlamında join’lenir.
- **Öz nitelik depolama**: `attribute_kv` (entity_id, attribute_type, attribute_key → `key_dictionary`, değer sütunları + `last_update_ts`, `version`). Sıra `attribute_kv_version_seq` optimistik güncelleme için kullanılır.
- **Anahtar sözlük**: `key_dictionary` hem `attribute_kv` hem `ts_kv` için metin anahtarları tamsayı kimliğe indirger.

## Zaman Serisi İşleme
- **ts_kv**: entity_id + key (dictionary) + zaman damgası + beş tür değerden biri (`bool_v/str_v/long_v/dbl_v/json_v`). PostgreSQL sürümü `PARTITION BY RANGE(ts)` ile günlük/aylık/yıllık alt bölümler yaratmayı destekler; varsayılan partition `ts_kv_indefinite`'dir.
- **ts_kv_latest**: Her entity/key için son değer + `version` alanı; en güncel okuma/yazma çakışmalarını engellemek için `ts_kv_latest_version_seq` kullanılır.
- **Temizlik/TTL**: `schema-ts-psql.sql` sistem süre-aşımı için partition düşüren `drop_partitions_by_system_ttl`, `cleanup_timeseries_by_ttl` ve cihaz/müşteri kırılımında silme yapan `delete_device_records_from_ts_kv` vb. fonksiyonları sağlar.
- **Timescale**: `schema-timescale.sql` aynı kolon setini kurar, `create_hypertable` çağrısıyla chunk’lara bölünür ve TTL temizliği için aynı PL/pgSQL prosedürlerini içerir.

## PostgreSQL’e Özgü Optimizasyonlar
- Ek indeksler `schema-entities-idx-psql-addon.sql` ile debug/event tablolarında (`rule_node_debug_event`, `rule_chain_debug_event`, `stats_event`, `lc_event`, `error_event`, `cf_debug_event`) zaman damgası DESC + NULLS LAST kombinasyonu tanımlanır; en son olay sorgularını hızlandırır.
- `ThingsboardPostgreSQLDialect` (`dao/.../ThingsboardPostgreSQLDialect.java`) Hibernate’e `ilike(arg1, arg2)` fonksiyon kalıbı ekler. `thingsboard.yml` içinde `spring.jpa.properties.hibernate.jdbc.lob.non_contextual_creation=true` ve `hibernate.dialect=org.thingsboard.server.dao.ThingsboardPostgreSQLDialect` ile etkinleştirilir.
- Şema büyük metin/sözlük alanları `varchar(10000000)` veya `jsonb` olarak tanımlar (mevcut SQL dosyalarındaki haliyle); binary OTA verileri `oid` ile tutulur.

## İşleme Akışı (Özet)
1. **Varlık meta verisi** REST/GRPC katmanında oluşturulur; DAO katmanı `schema-entities.sql` tablolara yazar, ilişkiler `relation` ile bağlanır.
2. **Öznitelikler** `attribute_kv`’ye entity + type (client/shared/server) bazında yazılır; anahtarlar `key_dictionary` üzerinden çözülür, `version` çakışma önler.
3. **Telemetri** `ts_kv` partition’larına eklenir; en güncel değerler `ts_kv_latest` tablosuna upsert edilir. TTL job’ları kiracı/müşteri/devices seviyesinde eski veriyi siler veya partition’ı düşürür.
4. **Olay ve kuyruk kayıtları** rule engine/edge senkronizasyonu için (`edge_event`, `queue`, `rpc`, debug_event tabloları) tutulur ve indeksler en yeni kayıtların hızlı taranmasını sağlar.

## Başlıca Referans Dosyaları
- Şema: `dao/src/main/resources/sql/schema-entities.sql`, `schema-entities-idx.sql`, `schema-entities-idx-psql-addon.sql`, `schema-ts-psql.sql`, `schema-ts-latest-psql.sql`, `schema-timescale.sql`.
- Kurulum kodu: `application/src/main/java/org/thingsboard/server/service/install/SqlEntityDatabaseSchemaService.java`, `SqlTsDatabaseSchemaService.java`, `TimescaleTsDatabaseSchemaService.java`, `SqlAbstractDatabaseSchemaService.java`.
- Hibernate/JPA: `dao/src/main/java/org/thingsboard/server/dao/ThingsboardPostgreSQLDialect.java`, `application/src/main/resources/thingsboard.yml`.
