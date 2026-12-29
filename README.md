Last updated: 2026-12-02

# مكتبة redis_om للغة APL

نماذج ريديس. كلمات عربية للغة APL تلف حزمة Python الحقيقية `redis_om`.

## التثبيت

```
عمار مكتبة تحميل redis_om
```

أو من داخل مشروعك:

```apl
استورد redis_om
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `redis_om`، فلازم تكون متسطبة:

```
pip install redis-om
```

## الكلمات اللي بتضيفها

**225 عنصراً عربياً** (الدوال: 213، الثوابت: 12).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ريديس_أوم_ريديسفل_إلى_ريديسفل_ستشيما` | `redis_om.redisvl.to_redisvl_schema` | دالة |
| `ريديس_أوم_ريديسفل_جلب_ريديسفل_فهرس` | `redis_om.redisvl.get_redisvl_index` | دالة |
| `ريديس_أوم_سيتينجس_جلب_روت_ميجراتيونس_دير` | `redis_om.settings.get_root_migrations_dir` | دالة |
| `ريديس_أوم_سيرتش_ريبلي_أزواج_إلى_قاموس` | `redis_om.search_reply.pairs_to_dict` | دالة |
| `ريديس_أوم_سيرتش_ريبلي_إلى_نص` | `redis_om.search_reply.to_string` | دالة |
| `ريديس_أوم_سيرتش_ريبلي_سيرتش_إجمالي` | `redis_om.search_reply.search_total` | دالة |
| `ريديس_أوم_سيرتش_ريبلي_سيرتش_دوكومينت_مفاتيح` | `redis_om.search_reply.search_document_keys` | دالة |
| `ريديس_أوم_سيرتش_ريبلي_سيرتش_دوكومينتس` | `redis_om.search_reply.search_documents` | دالة |
| `ريديس_أوم_سيرتش_ريبلي_فهرس_فيلد_ستشيما` | `redis_om.search_reply.index_field_schema` | دالة |
| `ريديس_أوم_سيرتش_ريبلي_فهرس_معلومات_اس_قاموس` | `redis_om.search_reply.index_info_as_dict` | دالة |
| `ريديس_أوم_سيرتش_ريبلي_نص_كيد` | `redis_om.search_reply.string_keyed` | دالة |
| `ريديس_أوم_كونيكتيونس_جلب_ريديس_كونيكتيون` | `redis_om.connections.get_redis_connection` | دالة |
| `ريديس_أوم_موديل_أنواع_بارس_ريديس` | `redis_om.model.types.parse_redis` | دالة |
| `ريديس_أوم_موديل_أنواع_جيو_صفّي` | `redis_om.model.types.GeoFilter` | دالة |
| `ريديس_أوم_موديل_أنواع_جيو_صفّي_فروم_كورديناتيس` | `redis_om.model.types.GeoFilter.from_coordinates` | دالة |
| `ريديس_أوم_موديل_توكين_يسكابير_توكين_يسكابير` | `redis_om.model.token_escaper.TokenEscaper` | دالة |
| `ريديس_أوم_موديل_توكين_يسكابير_توكين_يسكابير_يسكاب` | `redis_om.model.token_escaper.TokenEscaper.escape` | دالة |
| `ريديس_أوم_موديل_ريندير_تري_ريندير_تري` | `redis_om.model.render_tree.render_tree` | دالة |
| `ريديس_أوم_موديل_كلي_فهرس_شغّل_اسينك` | `redis_om.model.cli.index.run_async` | دالة |
| `ريديس_أوم_موديل_كلي_ميجرات_بيانات_شغّل_اسينك` | `redis_om.model.cli.migrate_data.run_async` | دالة |
| `ريديس_أوم_موديل_كلي_ميجرات_بيانات_هاندل_ريديس_يرورس` | `redis_om.model.cli.migrate_data.handle_redis_errors` | دالة |
| `ريديس_أوم_موديل_كلي_ميجرات_شغّل_اسينك` | `redis_om.model.cli.migrate.run_async` | دالة |
| `ريديس_أوم_موديل_كلي_ميجرات_هاندل_ريديس_يرورس` | `redis_om.model.cli.migrate.handle_redis_errors` | دالة |
| `ريديس_أوم_موديل_كويري_ريسولفير_اند` | `redis_om.model.query_resolver.And` | دالة |
| `ريديس_أوم_موديل_كويري_ريسولفير_كويري_ريسولفير` | `redis_om.model.query_resolver.QueryResolver` | دالة |
| `ريديس_أوم_موديل_كويري_ريسولفير_كويري_ريسولفير_ريسولف` | `redis_om.model.query_resolver.QueryResolver.resolve` | دالة |
| `ريديس_أوم_موديل_كويري_ريسولفير_لوجيكال_وبيراتور_فور_قائمة_من_يكسبريسيونس` | `redis_om.model.query_resolver.LogicalOperatorForListOfExpressions` | دالة |
| `ريديس_أوم_موديل_كويري_ريسولفير_نوت` | `redis_om.model.query_resolver.Not` | دالة |
| `ريديس_أوم_موديل_كويري_ريسولفير_ور` | `redis_om.model.query_resolver.Or` | دالة |
| `ريديس_أوم_موديل_موديل_KNN_يكسبريسيون` | `redis_om.model.model.KNNExpression` | دالة |
| `ريديس_أوم_موديل_موديل_أساس_ميتا` | `redis_om.model.model.BaseMeta` | دالة |
| `ريديس_أوم_موديل_موديل_احذف_بريفيكس` | `redis_om.model.model.remove_prefix` | دالة |
| `ريديس_أوم_موديل_موديل_افتراضي_ميتا` | `redis_om.model.model.DefaultMeta` | دالة |
| `ريديس_أوم_موديل_موديل_اوتير_نوع_ور_انوتاتيون` | `redis_om.model.model.outer_type_or_annotation` | دالة |
| `ريديس_أوم_موديل_موديل_بارتيال_موديل` | `redis_om.model.model.PartialModel` | دالة |
| `ريديس_أوم_موديل_موديل_بريماري_مفتاح` | `redis_om.model.model.PrimaryKey` | دالة |
| `ريديس_أوم_موديل_موديل_بريماري_مفتاح_اكسيسور` | `redis_om.model.model.PrimaryKeyAccessor` | دالة |
| `ريديس_أوم_موديل_موديل_بريماري_مفتاح_كريتور` | `redis_om.model.model.PrimaryKeyCreator` | دالة |
| `ريديس_أوم_موديل_موديل_بريماري_مفتاح_كريتور_إنشاء_بك` | `redis_om.model.model.PrimaryKeyCreator.create_pk` | دالة |
| `ريديس_أوم_موديل_موديل_بيبيلين_خطأ` | `redis_om.model.model.PipelineError` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري` | `redis_om.model.model.FindQuery` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_أول` | `redis_om.model.model.FindQuery.first` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_احذف` | `redis_om.model.model.FindQuery.delete` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_انسخ` | `redis_om.model.model.FindQuery.copy` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_باج` | `redis_om.model.model.FindQuery.page` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_جلب_عنصر` | `redis_om.model.model.FindQuery.get_item` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_جلب_كويري` | `redis_om.model.model.FindQuery.get_query` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_حدّث` | `redis_om.model.model.FindQuery.update` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_رتّب_حسب` | `redis_om.model.model.FindQuery.sort_by` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_ريسولف_ريديسيرتش_باجيناتيون` | `redis_om.model.model.FindQuery.resolve_redisearch_pagination` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_ريسولف_ريديسيرتش_رتّب_فيلدس` | `redis_om.model.model.FindQuery.resolve_redisearch_sort_fields` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_ريسولف_فيلد_نوع` | `redis_om.model.model.FindQuery.resolve_field_type` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_ريسولف_قيمة` | `redis_om.model.model.FindQuery.resolve_value` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_عدد` | `redis_om.model.model.FindQuery.count` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_فاليدات_بروجيكتيد_فيلدس` | `redis_om.model.model.FindQuery.validate_projected_fields` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_فاليدات_رتّب_فيلدس` | `redis_om.model.model.FindQuery.validate_sort_fields` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_فقط` | `redis_om.model.model.FindQuery.only` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_قاموس` | `redis_om.model.model.FindQuery.dict` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_قيم` | `redis_om.model.model.FindQuery.values` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_كل` | `redis_om.model.model.FindQuery.all` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_يكسباند_تاج_قيمة` | `redis_om.model.model.FindQuery.expand_tag_value` | دالة |
| `ريديس_أوم_موديل_موديل_جد_كويري_يكسيكوت` | `redis_om.model.model.FindQuery.execute` | دالة |
| `ريديس_أوم_موديل_موديل_جسون_موديل` | `redis_om.model.model.JsonModel` | دالة |
| `ريديس_أوم_موديل_موديل_جسون_موديل_جلب` | `redis_om.model.model.JsonModel.get` | دالة |
| `ريديس_أوم_موديل_موديل_جسون_موديل_حدّث` | `redis_om.model.model.JsonModel.update` | دالة |
| `ريديس_أوم_موديل_موديل_جسون_موديل_ريديسيرتش_ستشيما` | `redis_om.model.model.JsonModel.redisearch_schema` | دالة |
| `ريديس_أوم_موديل_موديل_جسون_موديل_ساف` | `redis_om.model.model.JsonModel.save` | دالة |
| `ريديس_أوم_موديل_موديل_جسون_موديل_ستشيما_فور_فيلدس` | `redis_om.model.model.JsonModel.schema_for_fields` | دالة |
| `ريديس_أوم_موديل_موديل_جسون_موديل_ستشيما_فور_نوع` | `redis_om.model.model.JsonModel.schema_for_type` | دالة |
| `ريديس_أوم_موديل_موديل_جسون_موديل_كل_بكس` | `redis_om.model.model.JsonModel.all_pks` | دالة |
| `ريديس_أوم_موديل_موديل_جلب_اوتير_نوع` | `redis_om.model.model.get_outer_type` | دالة |
| `ريديس_أوم_موديل_موديل_ديكود_ريديس_قيمة` | `redis_om.model.model.decode_redis_value` | دالة |
| `ريديس_أوم_موديل_موديل_ريدي_سيرتش_فيلد_أنواع` | `redis_om.model.model.RediSearchFieldTypes` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل` | `redis_om.model.model.RedisModel` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_أضف` | `redis_om.model.model.RedisModel.add` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_احذف` | `redis_om.model.model.RedisModel.delete` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_احذف_كثير` | `redis_om.model.model.RedisModel.delete_many` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_انتهاء` | `redis_om.model.model.RedisModel.expire` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_تشيك` | `redis_om.model.model.RedisModel.check` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_تشيك_تاريخ_ووقت_ستشيما_كومباتيبيليتي` | `redis_om.model.model.RedisModel.check_datetime_schema_compatibility` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_جد` | `redis_om.model.model.RedisModel.find` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_جلب` | `redis_om.model.model.RedisModel.get` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_جلب_انوتاتيونس` | `redis_om.model.model.RedisModel.get_annotations` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_حدّث` | `redis_om.model.model.RedisModel.update` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_خطأ` | `redis_om.model.model.RedisModelError` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_دب` | `redis_om.model.model.RedisModel.db` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_ريديسيرتش_ستشيما` | `redis_om.model.model.RedisModel.redisearch_schema` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_ساف` | `redis_om.model.model.RedisModel.save` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_فاليدات_بريماري_مفتاح` | `redis_om.model.model.RedisModel.validate_primary_key` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_فاليدات_بك` | `redis_om.model.model.RedisModel.validate_pk` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_فروم_ريديس` | `redis_om.model.model.RedisModel.from_redis` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_ماك_بريماري_مفتاح` | `redis_om.model.model.RedisModel.make_primary_key` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_ماك_مفتاح` | `redis_om.model.model.RedisModel.make_key` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_موديل_مفتاح` | `redis_om.model.model.RedisModel.key` | دالة |
| `ريديس_أوم_موديل_موديل_ريديس_وم_إعداد` | `redis_om.model.model.RedisOmConfig` | دالة |
| `ريديس_أوم_موديل_موديل_ريلاتيونشيب_معلومات` | `redis_om.model.model.RelationshipInfo` | دالة |
| `ريديس_أوم_موديل_موديل_سوبورتس_هاش_فيلد_يكسبيراتيون` | `redis_om.model.model.supports_hash_field_expiration` | دالة |
| `ريديس_أوم_موديل_موديل_شاولد_فهرس_فيلد` | `redis_om.model.model.should_index_field` | دالة |
| `ريديس_أوم_موديل_موديل_فاليدات_موديل_فيلدس` | `redis_om.model.model.validate_model_fields` | دالة |
| `ريديس_أوم_موديل_موديل_فيريفي_بيبيلين_ريسبونس` | `redis_om.model.model.verify_pipeline_response` | دالة |
| `ريديس_أوم_موديل_موديل_فيكتور_فيلد_خيارات` | `redis_om.model.model.VectorFieldOptions` | دالة |
| `ريديس_أوم_موديل_موديل_فيكتور_فيلد_خيارات_فلات` | `redis_om.model.model.VectorFieldOptions.flat` | دالة |
| `ريديس_أوم_موديل_موديل_فيكتور_فيلد_خيارات_هنسو` | `redis_om.model.model.VectorFieldOptions.hnsw` | دالة |
| `ريديس_أوم_موديل_موديل_فيلد` | `redis_om.model.model.Field` | دالة |
| `ريديس_أوم_موديل_موديل_فيلد_معلومات` | `redis_om.model.model.FieldInfo` | دالة |
| `ريديس_أوم_موديل_موديل_كونفيرت_أساس_64_إلى_بايتات` | `redis_om.model.model.convert_base64_to_bytes` | دالة |
| `ريديس_أوم_موديل_موديل_كونفيرت_بايتات_إلى_أساس_64` | `redis_om.model.model.convert_bytes_to_base64` | دالة |
| `ريديس_أوم_موديل_موديل_كونفيرت_بايتات_إلى_فيكتور` | `redis_om.model.model.convert_bytes_to_vector` | دالة |
| `ريديس_أوم_موديل_موديل_كونفيرت_تاريخ_ووقت_إلى_تيميستامب` | `redis_om.model.model.convert_datetime_to_timestamp` | دالة |
| `ريديس_أوم_موديل_موديل_كونفيرت_تيميستامب_إلى_تاريخ_ووقت` | `redis_om.model.model.convert_timestamp_to_datetime` | دالة |
| `ريديس_أوم_موديل_موديل_كونفيرت_فيكتور_إلى_بايتات` | `redis_om.model.model.convert_vector_to_bytes` | دالة |
| `ريديس_أوم_موديل_موديل_كونفيرت_يمبتي_سترينجس_إلى_لاشيء` | `redis_om.model.model.convert_empty_strings_to_none` | دالة |
| `ريديس_أوم_موديل_موديل_كويري_سينتاكس_خطأ` | `redis_om.model.model.QuerySyntaxError` | دالة |
| `ريديس_أوم_موديل_موديل_كويري_نوت_سوبورتيد_خطأ` | `redis_om.model.model.QueryNotSupportedError` | دالة |
| `ريديس_أوم_موديل_موديل_موديل_ميتا` | `redis_om.model.model.ModelMeta` | دالة |
| `ريديس_أوم_موديل_موديل_نوت_فاوند_خطأ` | `redis_om.model.model.NotFoundError` | دالة |
| `ريديس_أوم_موديل_موديل_نيجاتيد_يكسبريسيون` | `redis_om.model.model.NegatedExpression` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل` | `redis_om.model.model.HashModel` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل_انتهاء_فيلد` | `redis_om.model.model.HashModel.expire_field` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل_بيرسيست_فيلد` | `redis_om.model.model.HashModel.persist_field` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل_جلب` | `redis_om.model.model.HashModel.get` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل_حدّث` | `redis_om.model.model.HashModel.update` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل_ريديسيرتش_ستشيما` | `redis_om.model.model.HashModel.redisearch_schema` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل_ساف` | `redis_om.model.model.HashModel.save` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل_ستشيما_فور_فيلدس` | `redis_om.model.model.HashModel.schema_for_fields` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل_ستشيما_فور_نوع` | `redis_om.model.model.HashModel.schema_for_type` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل_فيلد_مدة_حياة` | `redis_om.model.model.HashModel.field_ttl` | دالة |
| `ريديس_أوم_موديل_موديل_هاش_موديل_كل_بكس` | `redis_om.model.model.HashModel.all_pks` | دالة |
| `ريديس_أوم_موديل_موديل_هل_سوبورتيد_كونتينير_نوع` | `redis_om.model.model.is_supported_container_type` | دالة |
| `ريديس_أوم_موديل_موديل_وبيراتورس` | `redis_om.model.model.Operators` | دالة |
| `ريديس_أوم_موديل_موديل_وليد_بريماري_مفتاح` | `redis_om.model.model.UlidPrimaryKey` | دالة |
| `ريديس_أوم_موديل_موديل_وليد_بريماري_مفتاح_إنشاء_بك` | `redis_om.model.model.UlidPrimaryKey.create_pk` | دالة |
| `ريديس_أوم_موديل_موديل_يكسبريسيون` | `redis_om.model.model.Expression` | دالة |
| `ريديس_أوم_موديل_موديل_يكسبريسيون_بروكسي` | `redis_om.model.model.ExpressionProxy` | دالة |
| `ريديس_أوم_موديل_موديل_يكسبريسيون_بروكسي_ستارتسويث` | `redis_om.model.model.ExpressionProxy.startswith` | دالة |
| `ريديس_أوم_موديل_موديل_يكسبريسيون_بروكسي_يحتوي` | `redis_om.model.model.ExpressionProxy.contains` | دالة |
| `ريديس_أوم_موديل_موديل_يكسبريسيون_بروكسي_يندسويث` | `redis_om.model.model.ExpressionProxy.endswith` | دالة |
| `ريديس_أوم_موديل_موديل_يمبيديد` | `redis_om.model.model.embedded` | دالة |
| `ريديس_أوم_موديل_موديل_يمبيديد_جسون_موديل` | `redis_om.model.model.EmbeddedJsonModel` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_أساس_ميجراتيون` | `redis_om.model.migrations.data.base.BaseMigration` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_أساس_ميجراتيون_دون` | `redis_om.model.migrations.data.base.BaseMigration.down` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_أساس_ميجراتيون_كان_شغّل` | `redis_om.model.migrations.data.base.BaseMigration.can_run` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_أساس_ميجراتيون_وب` | `redis_om.model.migrations.data.base.BaseMigration.up` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_بيانات_ميجراتيون_خطأ` | `redis_om.model.migrations.data.base.DataMigrationError` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_بيرفورمانك_مونيتور` | `redis_om.model.migrations.data.base.PerformanceMonitor` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_بيرفورمانك_مونيتور_بدء` | `redis_om.model.migrations.data.base.PerformanceMonitor.start` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_بيرفورمانك_مونيتور_جلب_إحصاءات` | `redis_om.model.migrations.data.base.PerformanceMonitor.get_stats` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_بيرفورمانك_مونيتور_حدّث_بروجريس` | `redis_om.model.migrations.data.base.PerformanceMonitor.update_progress` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_بيرفورمانك_مونيتور_ريكورد_باتش_وقت` | `redis_om.model.migrations.data.base.PerformanceMonitor.record_batch_time` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_أساس_بيرفورمانك_مونيتور_فينيش` | `redis_om.model.migrations.data.base.PerformanceMonitor.finish` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_تاريخ_ووقت_فيلد_ديتيكتور` | `redis_om.model.migrations.data.builtin.datetime_migration.DatetimeFieldDetector` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_تاريخ_ووقت_فيلد_ديتيكتور_تشيك_فور_ستشيما_ميسماتشيس` | `redis_om.model.migrations.data.builtin.datetime_migration.DatetimeFieldDetector.check_for_schema_mismatches` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_تاريخ_ووقت_فيلد_ميجراتيون` | `redis_om.model.migrations.data.builtin.datetime_migration.DatetimeFieldMigration` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_تاريخ_ووقت_فيلد_ميجراتيون_جلب_ميجراتيون_إحصاءات` | `redis_om.model.migrations.data.builtin.datetime_migration.DatetimeFieldMigration.get_migration_stats` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ستشيما_ميسماتش_خطأ` | `redis_om.model.migrations.data.builtin.datetime_migration.SchemaMismatchError` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_كونفيرسيون_فيلور_نمط` | `redis_om.model.migrations.data.builtin.datetime_migration.ConversionFailureMode` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_إحصاءات` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationStats` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_إحصاءات_أضف_بروسيسيد_مفتاح` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationStats.add_processed_key` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_إحصاءات_أضف_سكيبيد_فيلد` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationStats.add_skipped_field` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_إحصاءات_أضف_كونفيرتيد_فيلد` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationStats.add_converted_field` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_إحصاءات_أضف_كونفيرسيون_خطأ` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationStats.add_conversion_error` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_إحصاءات_جلب_سوماري` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationStats.get_summary` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_حالة` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationState` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_حالة_امسح_بروجريس` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationState.clear_progress` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_حالة_حمّل_بروجريس` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationState.load_progress` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_حالة_دون` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationState.down` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_حالة_ساف_بروجريس` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationState.save_progress` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_حالة_كان_شغّل` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationState.can_run` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_حالة_وب` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationState.up` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_بويلتين_تاريخ_ووقت_ميجراتيون_ميجراتيون_حالة_يملك_سافيد_بروجريس` | `redis_om.model.migrations.data.builtin.datetime_migration.MigrationState.has_saved_progress` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور` | `redis_om.model.migrations.data.migrator.DataMigrator` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_إنشاء_ميجراتيون_ملف` | `redis_om.model.migrations.data.migrator.DataMigrator.create_migration_file` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_جلب_ابليد_ميجراتيونس` | `redis_om.model.migrations.data.migrator.DataMigrator.get_applied_migrations` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_جلب_بيندينج_ميجراتيونس` | `redis_om.model.migrations.data.migrator.DataMigrator.get_pending_migrations` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_ديسكوفير_ميجراتيونس` | `redis_om.model.migrations.data.migrator.DataMigrator.discover_migrations` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_رولباك_ميجراتيون` | `redis_om.model.migrations.data.migrator.DataMigrator.rollback_migration` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_ستاتوس` | `redis_om.model.migrations.data.migrator.DataMigrator.status` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_شغّل_ميجراتيونس` | `redis_om.model.migrations.data.migrator.DataMigrator.run_migrations` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_شغّل_ميجراتيونس_ويث_مونيتورينج` | `redis_om.model.migrations.data.migrator.DataMigrator.run_migrations_with_monitoring` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_مارك_ميجراتيون_ابليد` | `redis_om.model.migrations.data.migrator.DataMigrator.mark_migration_applied` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_مارك_ميجراتيون_ونابليد` | `redis_om.model.migrations.data.migrator.DataMigrator.mark_migration_unapplied` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_أساس_أساس_ستشيما_ميجراتيون` | `redis_om.model.migrations.schema.base.BaseSchemaMigration` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_أساس_أساس_ستشيما_ميجراتيون_دون` | `redis_om.model.migrations.schema.base.BaseSchemaMigration.down` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_أساس_أساس_ستشيما_ميجراتيون_وب` | `redis_om.model.migrations.schema.base.BaseSchemaMigration.up` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_أساس_ستشيما_ميجراتيون_خطأ` | `redis_om.model.migrations.schema.base.SchemaMigrationError` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_إنشاء_فهرس` | `redis_om.model.migrations.schema.legacy_migrator.create_index` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_ستشيما_ديتيكتور` | `redis_om.model.migrations.schema.legacy_migrator.SchemaDetector` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_ستشيما_ديتيكتور_ديتيكت_ميجراتيونس` | `redis_om.model.migrations.schema.legacy_migrator.SchemaDetector.detect_migrations` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_ستشيما_ديتيكتور_شغّل` | `redis_om.model.migrations.schema.legacy_migrator.SchemaDetector.run` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_ستشيما_نص_مفتاح` | `redis_om.model.migrations.schema.legacy_migrator.schema_text_key` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_ستشيما_هاش_مفتاح` | `redis_om.model.migrations.schema.legacy_migrator.schema_hash_key` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_فهرس_ميجراتيون` | `redis_om.model.migrations.schema.legacy_migrator.IndexMigration` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_فهرس_ميجراتيون_أسقط` | `redis_om.model.migrations.schema.legacy_migrator.IndexMigration.drop` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_فهرس_ميجراتيون_إنشاء` | `redis_om.model.migrations.schema.legacy_migrator.IndexMigration.create` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_فهرس_ميجراتيون_شغّل` | `redis_om.model.migrations.schema.legacy_migrator.IndexMigration.run` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_ميجراتيون_اكتيون` | `redis_om.model.migrations.schema.legacy_migrator.MigrationAction` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_ميجراتيون_خطأ` | `redis_om.model.migrations.schema.legacy_migrator.MigrationError` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ليجاسي_ميجراتور_يمبورت_سوبمودوليس` | `redis_om.model.migrations.schema.legacy_migrator.import_submodules` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور` | `redis_om.model.migrations.schema.migrator.SchemaMigrator` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور_إنشاء_ميجراتيون_ملف` | `redis_om.model.migrations.schema.migrator.SchemaMigrator.create_migration_file` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور_جلب_ابليد` | `redis_om.model.migrations.schema.migrator.SchemaMigrator.get_applied` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور_دونجراد` | `redis_om.model.migrations.schema.migrator.SchemaMigrator.downgrade` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور_ديسكوفير_ميجراتيونس` | `redis_om.model.migrations.schema.migrator.SchemaMigrator.discover_migrations` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور_رولباك` | `redis_om.model.migrations.schema.migrator.SchemaMigrator.rollback` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور_ستاتوس` | `redis_om.model.migrations.schema.migrator.SchemaMigrator.status` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور_شغّل` | `redis_om.model.migrations.schema.migrator.SchemaMigrator.run` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور_مارك_ابليد` | `redis_om.model.migrations.schema.migrator.SchemaMigrator.mark_applied` | دالة |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور_مارك_ونابليد` | `redis_om.model.migrations.schema.migrator.SchemaMigrator.mark_unapplied` | دالة |
| `ريديس_أوم_موديل_ينكوديرس_جسونابل_ينكودير` | `redis_om.model.encoders.jsonable_encoder` | دالة |
| `ريديس_أوم_موديل_ينكوديرس_جينيرات_ينكوديرس_حسب_كلاس_توبليس` | `redis_om.model.encoders.generate_encoders_by_class_tuples` | دالة |
| `ريديس_أوم_وتيل_هل_اسينك_نمط` | `redis_om.util.is_async_mode` | دالة |
| `ريديس_أوم_وتيل_هل_نوميريك_نوع` | `redis_om.util.is_numeric_type` | دالة |
| `ريديس_أوم_وتيل_يملك_نوميريك_ينير_نوع` | `redis_om.util.has_numeric_inner_type` | دالة |
| `ريديس_أوم_موديل_أنواع_بيدانتيك_V2` | `redis_om.model.types.PYDANTIC_V2` | ثابت |
| `ريديس_أوم_موديل_توكين_يسكابير_توكين_يسكابير_افتراضي_يسكابيد_CHARS` | `redis_om.model.token_escaper.TokenEscaper.DEFAULT_ESCAPED_CHARS` | ثابت |
| `ريديس_أوم_موديل_موديل_ASYNC_MODE` | `redis_om.model.model.ASYNC_MODE` | ثابت |
| `ريديس_أوم_موديل_موديل_افتراضي_PAGE_SIZE` | `redis_om.model.model.DEFAULT_PAGE_SIZE` | ثابت |
| `ريديس_أوم_موديل_موديل_افتراضي_ريديسيرتش_FIELD_سيباراتور` | `redis_om.model.model.DEFAULT_REDISEARCH_FIELD_SEPARATOR` | ثابت |
| `ريديس_أوم_موديل_موديل_بيدانتيك_V2` | `redis_om.model.model.PYDANTIC_V2` | ثابت |
| `ريديس_أوم_موديل_موديل_سينجل_VALUE_TAG_FIELD_سيباراتور` | `redis_om.model.model.SINGLE_VALUE_TAG_FIELD_SEPARATOR` | ثابت |
| `ريديس_أوم_موديل_موديل_يرورس_URL` | `redis_om.model.model.ERRORS_URL` | ثابت |
| `ريديس_أوم_موديل_ميجراتيونس_بيانات_ميجراتور_بيانات_ميجراتور_ابليد_ميجراتيونس_KEY` | `redis_om.model.migrations.data.migrator.DataMigrator.APPLIED_MIGRATIONS_KEY` | ثابت |
| `ريديس_أوم_موديل_ميجراتيونس_ستشيما_ميجراتور_ستشيما_ميجراتور_ابليد_ميجراتيونس_KEY` | `redis_om.model.migrations.schema.migrator.SchemaMigrator.APPLIED_MIGRATIONS_KEY` | ثابت |
| `ريديس_أوم_موديل_ينكوديرس_بيدانتيك_V2` | `redis_om.model.encoders.PYDANTIC_V2` | ثابت |
| `ريديس_أوم_وتيل_ASYNC_MODE` | `redis_om.util.ASYNC_MODE` | ثابت |
