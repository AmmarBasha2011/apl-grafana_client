Last updated: 2026-12-06

# مكتبة grafana_client للغة APL

مكتبة grafana_client للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `grafana_client`.

## التثبيت

```
عمار مكتبة تحميل grafana_client
```

أو من داخل مشروعك:

```apl
استورد grafana_client
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `grafana_client`، فلازم تكون متسطبة:

```
pip install grafana-client
```

## الكلمات اللي بتضيفها

**272 عنصراً عربياً** (الدوال: 267، الثوابت: 5).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جرافانا_كلينت_ابي_اسينك_جرافانا_ابي` | `grafana_client.api.AsyncGrafanaApi` | دالة |
| `جرافانا_كلينت_ابي_اسينك_جرافانا_ابي_كونيكت` | `grafana_client.api.AsyncGrafanaApi.connect` | دالة |
| `جرافانا_كلينت_ابي_جرافانا_ابي` | `grafana_client.api.GrafanaApi` | دالة |
| `جرافانا_كلينت_ابي_جرافانا_ابي_جلب_فيرسيون` | `grafana_client.api.GrafanaApi.get_version` | دالة |
| `جرافانا_كلينت_ابي_جرافانا_ابي_فروم_ورل` | `grafana_client.api.GrafanaApi.from_url` | دالة |
| `جرافانا_كلينت_ابي_جرافانا_ابي_فروم_ينف` | `grafana_client.api.GrafanaApi.from_env` | دالة |
| `جرافانا_كلينت_ابي_جرافانا_ابي_كونيكت` | `grafana_client.api.GrafanaApi.connect` | دالة |
| `جرافانا_كلينت_كلينت_اسينك_جرافانا_كلينت` | `grafana_client.client.AsyncGrafanaClient` | دالة |
| `جرافانا_كلينت_كلينت_توكين_اوث` | `grafana_client.client.TokenAuth` | دالة |
| `جرافانا_كلينت_كلينت_جرافانا_استثناء` | `grafana_client.client.GrafanaException` | دالة |
| `جرافانا_كلينت_كلينت_جرافانا_باد_ينبوت_خطأ` | `grafana_client.client.GrafanaBadInputError` | دالة |
| `جرافانا_كلينت_كلينت_جرافانا_سيرفير_خطأ` | `grafana_client.client.GrafanaServerError` | دالة |
| `جرافانا_كلينت_كلينت_جرافانا_كلينت` | `grafana_client.client.GrafanaClient` | دالة |
| `جرافانا_كلينت_كلينت_جرافانا_كلينت_خطأ` | `grafana_client.client.GrafanaClientError` | دالة |
| `جرافانا_كلينت_كلينت_جرافانا_مهلة_خطأ` | `grafana_client.client.GrafanaTimeoutError` | دالة |
| `جرافانا_كلينت_كلينت_جرافانا_وناوثوريزيد_خطأ` | `grafana_client.client.GrafanaUnauthorizedError` | دالة |
| `جرافانا_كلينت_كلينت_هيدير_اوث` | `grafana_client.client.HeaderAuth` | دالة |
| `جرافانا_كلينت_كنوليدج_جلب_هيلثتشيك_يكسبريسيون` | `grafana_client.knowledge.get_healthcheck_expression` | دالة |
| `جرافانا_كلينت_كنوليدج_داتاساورك_فاكتوري` | `grafana_client.knowledge.datasource_factory` | دالة |
| `جرافانا_كلينت_كنوليدج_كويري_فاكتوري` | `grafana_client.knowledge.query_factory` | دالة |
| `جرافانا_كلينت_موديل_بيرسونال_بريفيرينسيس` | `grafana_client.model.PersonalPreferences` | دالة |
| `جرافانا_كلينت_موديل_بيرسونال_بريفيرينسيس_اسديكت` | `grafana_client.model.PersonalPreferences.asdict` | دالة |
| `جرافانا_كلينت_موديل_بيرسونال_بريفيرينسيس_قاموس_فاكتوري_صفّي_لاشيء` | `grafana_client.model.PersonalPreferences.dict_factory_filter_none` | دالة |
| `جرافانا_كلينت_موديل_داتاساورك_موديل` | `grafana_client.model.DatasourceModel` | دالة |
| `جرافانا_كلينت_موديل_داتاساورك_موديل_اسديكت` | `grafana_client.model.DatasourceModel.asdict` | دالة |
| `جرافانا_كلينت_موديل_داتاساورك_هيلث_ريسبونس` | `grafana_client.model.DatasourceHealthResponse` | دالة |
| `جرافانا_كلينت_موديل_داتاساورك_هيلث_ريسبونس_اسديكت` | `grafana_client.model.DatasourceHealthResponse.asdict` | دالة |
| `جرافانا_كلينت_موديل_داتاساورك_هيلث_ريسبونس_اسديكت_كومباكت` | `grafana_client.model.DatasourceHealthResponse.asdict_compact` | دالة |
| `جرافانا_كلينت_موديل_داتاساورك_يدينتيفير` | `grafana_client.model.DatasourceIdentifier` | دالة |
| `جرافانا_كلينت_وتيل_إلى_قائمة` | `grafana_client.util.to_list` | دالة |
| `جرافانا_كلينت_وتيل_اس_منطقي` | `grafana_client.util.as_bool` | دالة |
| `جرافانا_كلينت_وتيل_سيتوب_تسجيل` | `grafana_client.util.setup_logging` | دالة |
| `جرافانا_كلينت_وتيل_فورمات_بارام_قيمة` | `grafana_client.util.format_param_value` | دالة |
| `جرافانا_كلينت_يليمينتس_أساس_أساس` | `grafana_client.elements.base.Base` | دالة |
| `جرافانا_كلينت_يليمينتس_ادمين_ادمين` | `grafana_client.elements.admin.Admin` | دالة |
| `جرافانا_كلينت_يليمينتس_ادمين_ادمين_إحصاءات` | `grafana_client.elements.admin.Admin.stats` | دالة |
| `جرافانا_كلينت_يليمينتس_ادمين_ادمين_إنشاء_وسير` | `grafana_client.elements.admin.Admin.create_user` | دالة |
| `جرافانا_كلينت_يليمينتس_ادمين_ادمين_احذف_وسير` | `grafana_client.elements.admin.Admin.delete_user` | دالة |
| `جرافانا_كلينت_يليمينتس_ادمين_ادمين_باوس_كل_اليرتس` | `grafana_client.elements.admin.Admin.pause_all_alerts` | دالة |
| `جرافانا_كلينت_يليمينتس_ادمين_ادمين_تشانج_وسير_باسورد` | `grafana_client.elements.admin.Admin.change_user_password` | دالة |
| `جرافانا_كلينت_يليمينتس_ادمين_ادمين_تشانج_وسير_بيرميسيونس` | `grafana_client.elements.admin.Admin.change_user_permissions` | دالة |
| `جرافانا_كلينت_يليمينتس_ادمين_ادمين_سيتينجس` | `grafana_client.elements.admin.Admin.settings` | دالة |
| `جرافانا_كلينت_يليمينتس_ادمين_ادمين_ضبط_وسير_ينابليد` | `grafana_client.elements.admin.Admin.set_user_enabled` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_إنشاء_اليرترول` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.create_alertrule` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_إنشاء_كونتاكتبوينت` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.create_contactpoint` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_إنشاء_موت_تيمينج` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.create_mute_timing` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_إنشاء_ور_حدّث_تيمبلات` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.create_or_update_template` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_احذف_اليرترول` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.delete_alertrule` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_احذف_تيمبلات` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.delete_template` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_احذف_كونتاكتبوينت` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.delete_contactpoint` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_احذف_موت_تيمينج` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.delete_mute_timing` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_احذف_نوتيفيكاتيون_بوليسي_تري` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.delete_notification_policy_tree` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_جلب_اليرترول` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.get_alertrule` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_جلب_اليرتروليس_كل` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.get_alertrules_all` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_جلب_تيمبلات` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.get_template` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_جلب_تيمبلاتيس` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.get_templates` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_جلب_رول_جمّع` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.get_rule_group` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_جلب_كونتاكتبوينتس` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.get_contactpoints` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_جلب_موت_تيمينج` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.get_mute_timing` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_جلب_موت_تيمينجس` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.get_mute_timings` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_جلب_نوتيفيكاتيون_بوليسي_تري` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.get_notification_policy_tree` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_حدّث_اليرترول` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.update_alertrule` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_حدّث_رول_جمّع` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.update_rule_group` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_حدّث_كونتاكتبوينت` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.update_contactpoint` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_حدّث_موت_تيمينج` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.update_mute_timing` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_بروفيسيونينج_اليرتينج_بروفيسيونينج_ضبط_نوتيفيكاتيون_بوليسي_تري` | `grafana_client.elements.alerting_provisioning.AlertingProvisioning.set_notification_policy_tree` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_اليرتينج` | `grafana_client.elements.alerting_legacy.Alerting` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_اليرتينج_إنشاء_اليرترول` | `grafana_client.elements.alerting_legacy.Alerting.create_alertrule` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_اليرتينج_احذف_اليرترول` | `grafana_client.elements.alerting_legacy.Alerting.delete_alertrule` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_اليرتينج_جلب_اليرترول` | `grafana_client.elements.alerting_legacy.Alerting.get_alertrule` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_اليرتينج_جلب_ماناجيداليرتس_كل` | `grafana_client.elements.alerting_legacy.Alerting.get_managedalerts_all` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_اليرتينج_حدّث_اليرترول` | `grafana_client.elements.alerting_legacy.Alerting.update_alertrule` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_نوتيفيكاتيونس` | `grafana_client.elements.alerting_legacy.Notifications` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_نوتيفيكاتيونس_إنشاء_تشانيل` | `grafana_client.elements.alerting_legacy.Notifications.create_channel` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_نوتيفيكاتيونس_احذف_نوتيفيكاتيون_حسب_ويد` | `grafana_client.elements.alerting_legacy.Notifications.delete_notification_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_نوتيفيكاتيونس_احذف_نوتيفيكاتيون_حسب_يد` | `grafana_client.elements.alerting_legacy.Notifications.delete_notification_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_نوتيفيكاتيونس_جلب_تشانيل_حسب_ويد` | `grafana_client.elements.alerting_legacy.Notifications.get_channel_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_نوتيفيكاتيونس_جلب_تشانيل_حسب_يد` | `grafana_client.elements.alerting_legacy.Notifications.get_channel_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_نوتيفيكاتيونس_جلب_تشانيلس` | `grafana_client.elements.alerting_legacy.Notifications.get_channels` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_نوتيفيكاتيونس_حدّث_تشانيل_حسب_ويد` | `grafana_client.elements.alerting_legacy.Notifications.update_channel_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_نوتيفيكاتيونس_حدّث_تشانيل_حسب_يد` | `grafana_client.elements.alerting_legacy.Notifications.update_channel_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_نوتيفيكاتيونس_لوكوب_تشانيلس` | `grafana_client.elements.alerting_legacy.Notifications.lookup_channels` | دالة |
| `جرافانا_كلينت_يليمينتس_اليرتينج_ليجاسي_يميت_ديبريكاتيون_وارنينج` | `grafana_client.elements.alerting_legacy.emit_deprecation_warning` | دالة |
| `جرافانا_كلينت_يليمينتس_انوتاتيونس_انوتاتيونس` | `grafana_client.elements.annotations.Annotations` | دالة |
| `جرافانا_كلينت_يليمينتس_انوتاتيونس_انوتاتيونس_أضف_انوتاتيون` | `grafana_client.elements.annotations.Annotations.add_annotation` | دالة |
| `جرافانا_كلينت_يليمينتس_انوتاتيونس_انوتاتيونس_أضف_انوتاتيون_جرافيت` | `grafana_client.elements.annotations.Annotations.add_annotation_graphite` | دالة |
| `جرافانا_كلينت_يليمينتس_انوتاتيونس_انوتاتيونس_احذف_انوتاتيونس_حسب_يد` | `grafana_client.elements.annotations.Annotations.delete_annotations_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_انوتاتيونس_انوتاتيونس_بارتيال_حدّث_انوتاتيون` | `grafana_client.elements.annotations.Annotations.partial_update_annotation` | دالة |
| `جرافانا_كلينت_يليمينتس_انوتاتيونس_انوتاتيونس_جد_انوتاتيونس` | `grafana_client.elements.annotations.Annotations.find_annotations` | دالة |
| `جرافانا_كلينت_يليمينتس_انوتاتيونس_انوتاتيونس_جلب_انوتاتيون` | `grafana_client.elements.annotations.Annotations.get_annotation` | دالة |
| `جرافانا_كلينت_يليمينتس_انوتاتيونس_انوتاتيونس_حدّث_انوتاتيون` | `grafana_client.elements.annotations.Annotations.update_annotation` | دالة |
| `جرافانا_كلينت_يليمينتس_بلوجين_بلوجين` | `grafana_client.elements.plugin.Plugin` | دالة |
| `جرافانا_كلينت_يليمينتس_بلوجين_بلوجين_حسب_يد` | `grafana_client.elements.plugin.Plugin.by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_بلوجين_بلوجين_قائمة` | `grafana_client.elements.plugin.Plugin.list` | دالة |
| `جرافانا_كلينت_يليمينتس_بلوجين_بلوجين_ميتريكس` | `grafana_client.elements.plugin.Plugin.metrics` | دالة |
| `جرافانا_كلينت_يليمينتس_بلوجين_بلوجين_هيلث` | `grafana_client.elements.plugin.Plugin.health` | دالة |
| `جرافانا_كلينت_يليمينتس_بلوجين_بلوجين_ونينستال` | `grafana_client.elements.plugin.Plugin.uninstall` | دالة |
| `جرافانا_كلينت_يليمينتس_بلوجين_بلوجين_ينستال` | `grafana_client.elements.plugin.Plugin.install` | دالة |
| `جرافانا_كلينت_يليمينتس_بلوجين_جلب_بلوجين_حسب_يد` | `grafana_client.elements.plugin.get_plugin_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس` | `grafana_client.elements.team.Teams` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_أضف_تيم` | `grafana_client.elements.team.Teams.add_team` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_أضف_تيم_ميمبير` | `grafana_client.elements.team.Teams.add_team_member` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_أضف_تيم_يكستيرنال_جمّع` | `grafana_client.elements.team.Teams.add_team_external_group` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_احذف_تيم` | `grafana_client.elements.team.Teams.delete_team` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_احذف_تيم_ميمبير` | `grafana_client.elements.team.Teams.remove_team_member` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_احذف_تيم_يكستيرنال_جمّع` | `grafana_client.elements.team.Teams.remove_team_external_group` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_جلب_بريفيرينسيس` | `grafana_client.elements.team.Teams.get_preferences` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_جلب_تيم` | `grafana_client.elements.team.Teams.get_team` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_جلب_تيم_بريفيرينسيس` | `grafana_client.elements.team.Teams.get_team_preferences` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_جلب_تيم_حسب_اسم` | `grafana_client.elements.team.Teams.get_team_by_name` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_جلب_تيم_ميمبيرس` | `grafana_client.elements.team.Teams.get_team_members` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_جلب_تيم_يكستيرنال_جمّع` | `grafana_client.elements.team.Teams.get_team_external_group` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_حدّث_بريفيرينسيس` | `grafana_client.elements.team.Teams.update_preferences` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_حدّث_تيم` | `grafana_client.elements.team.Teams.update_team` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_حدّث_تيم_بريفيرينسيس` | `grafana_client.elements.team.Teams.update_team_preferences` | دالة |
| `جرافانا_كلينت_يليمينتس_تيم_تيمس_سيرتش_تيمس` | `grafana_client.elements.team.Teams.search_teams` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك` | `grafana_client.elements.datasource.Datasource` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_أضف_داتاساورك_بيرميسيونس` | `grafana_client.elements.datasource.Datasource.add_datasource_permissions` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_إنشاء_داتاساورك` | `grafana_client.elements.datasource.Datasource.create_datasource` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_احذف_داتاساورك_بيرميسيونس` | `grafana_client.elements.datasource.Datasource.remove_datasource_permissions` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_احذف_داتاساورك_حسب_اسم` | `grafana_client.elements.datasource.Datasource.delete_datasource_by_name` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_احذف_داتاساورك_حسب_ويد` | `grafana_client.elements.datasource.Datasource.delete_datasource_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_احذف_داتاساورك_حسب_يد` | `grafana_client.elements.datasource.Datasource.delete_datasource_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_بارس_هيلث_ريسبونس_بيانات` | `grafana_client.elements.datasource.Datasource.parse_health_response_data` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_بارس_هيلث_ريسبونس_ريسولتس` | `grafana_client.elements.datasource.Datasource.parse_health_response_results` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_جد_داتاساورك` | `grafana_client.elements.datasource.Datasource.find_datasource` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_جلب` | `grafana_client.elements.datasource.Datasource.get` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_جلب_داتاساورك_بروكسي_بيانات` | `grafana_client.elements.datasource.Datasource.get_datasource_proxy_data` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_جلب_داتاساورك_بيرميسيونس` | `grafana_client.elements.datasource.Datasource.get_datasource_permissions` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_جلب_داتاساورك_حسب_اسم` | `grafana_client.elements.datasource.Datasource.get_datasource_by_name` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_جلب_داتاساورك_حسب_ويد` | `grafana_client.elements.datasource.Datasource.get_datasource_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_جلب_داتاساورك_حسب_يد` | `grafana_client.elements.datasource.Datasource.get_datasource_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_جلب_داتاساورك_يد_حسب_اسم` | `grafana_client.elements.datasource.Datasource.get_datasource_id_by_name` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_حدّث_داتاساورك` | `grafana_client.elements.datasource.Datasource.update_datasource` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_حدّث_داتاساورك_حسب_ويد` | `grafana_client.elements.datasource.Datasource.update_datasource_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_ديسابل_داتاساورك_بيرميسيونس` | `grafana_client.elements.datasource.Datasource.disable_datasource_permissions` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_سمارتكويري` | `grafana_client.elements.datasource.Datasource.smartquery` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_سيريس` | `grafana_client.elements.datasource.Datasource.series` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_قائمة_داتاساورسيس` | `grafana_client.elements.datasource.Datasource.list_datasources` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_كويري` | `grafana_client.elements.datasource.Datasource.query` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_كويري_مدى` | `grafana_client.elements.datasource.Datasource.query_range` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_هيلث` | `grafana_client.elements.datasource.Datasource.health` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_هيلث_تشيك` | `grafana_client.elements.datasource.Datasource.health_check` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_هيلث_ينكويري` | `grafana_client.elements.datasource.Datasource.health_inquiry` | دالة |
| `جرافانا_كلينت_يليمينتس_داتاساورك_داتاساورك_ينابل_داتاساورك_بيرميسيونس` | `grafana_client.elements.datasource.Datasource.enable_datasource_permissions` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد` | `grafana_client.elements.dashboard.Dashboard` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_احذف_داشبورد` | `grafana_client.elements.dashboard.Dashboard.delete_dashboard` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_جلب_بيرميسيونس_جينيريك` | `grafana_client.elements.dashboard.Dashboard.get_permissions_generic` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_جلب_بيرميسيونس_حسب_ويد` | `grafana_client.elements.dashboard.Dashboard.get_permissions_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_جلب_بيرميسيونس_حسب_يد` | `grafana_client.elements.dashboard.Dashboard.get_permissions_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_جلب_داشبورد` | `grafana_client.elements.dashboard.Dashboard.get_dashboard` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_جلب_داشبورد_بيرميسيونس` | `grafana_client.elements.dashboard.Dashboard.get_dashboard_permissions` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_جلب_داشبورد_حسب_اسم` | `grafana_client.elements.dashboard.Dashboard.get_dashboard_by_name` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_جلب_داشبوردس_تاجس` | `grafana_client.elements.dashboard.Dashboard.get_dashboards_tags` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_جلب_هوم_داشبورد` | `grafana_client.elements.dashboard.Dashboard.get_home_dashboard` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_حدّث_بيرميسيونس_جينيريك` | `grafana_client.elements.dashboard.Dashboard.update_permissions_generic` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_حدّث_بيرميسيونس_حسب_ويد` | `grafana_client.elements.dashboard.Dashboard.update_permissions_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_حدّث_بيرميسيونس_حسب_يد` | `grafana_client.elements.dashboard.Dashboard.update_permissions_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_حدّث_داشبورد` | `grafana_client.elements.dashboard.Dashboard.update_dashboard` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_داشبورد_حدّث_داشبورد_بيرميسيونس` | `grafana_client.elements.dashboard.Dashboard.update_dashboard_permissions` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس` | `grafana_client.elements.dashboard_versions.DashboardVersions` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_ابي_مسار` | `grafana_client.elements.dashboard_versions.DashboardVersions.api_path` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_جلب_داشبورد_فيرسيون` | `grafana_client.elements.dashboard_versions.DashboardVersions.get_dashboard_version` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_جلب_داشبورد_فيرسيون_حسب_ويد` | `grafana_client.elements.dashboard_versions.DashboardVersions.get_dashboard_version_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_جلب_داشبورد_فيرسيون_حسب_يد` | `grafana_client.elements.dashboard_versions.DashboardVersions.get_dashboard_version_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_جلب_داشبورد_فيرسيونس` | `grafana_client.elements.dashboard_versions.DashboardVersions.get_dashboard_versions` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_جلب_داشبورد_فيرسيونس_حسب_ويد` | `grafana_client.elements.dashboard_versions.DashboardVersions.get_dashboard_versions_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_جلب_داشبورد_فيرسيونس_حسب_يد` | `grafana_client.elements.dashboard_versions.DashboardVersions.get_dashboard_versions_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_ريستور_داشبورد` | `grafana_client.elements.dashboard_versions.DashboardVersions.restore_dashboard` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_ريستور_داشبورد_حسب_ويد` | `grafana_client.elements.dashboard_versions.DashboardVersions.restore_dashboard_by_uid` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_ريستور_داشبورد_حسب_يد` | `grafana_client.elements.dashboard_versions.DashboardVersions.restore_dashboard_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_داشبورد_فيرسيونس_داشبورد_فيرسيونس_كالكولات_ديف` | `grafana_client.elements.dashboard_versions.DashboardVersions.calculate_diff` | دالة |
| `جرافانا_كلينت_يليمينتس_رباك_رباك` | `grafana_client.elements.rbac.Rbac` | دالة |
| `جرافانا_كلينت_يليمينتس_رباك_رباك_أضف_رباك_رول_تيم` | `grafana_client.elements.rbac.Rbac.add_rbac_role_team` | دالة |
| `جرافانا_كلينت_يليمينتس_رباك_رباك_أضف_رباك_روليس_تيم` | `grafana_client.elements.rbac.Rbac.add_rbac_roles_team` | دالة |
| `جرافانا_كلينت_يليمينتس_رباك_رباك_إنشاء_رباك_رول` | `grafana_client.elements.rbac.Rbac.create_rbac_role` | دالة |
| `جرافانا_كلينت_يليمينتس_رباك_رباك_احذف_رباك_رول_تيم` | `grafana_client.elements.rbac.Rbac.remove_rbac_role_team` | دالة |
| `جرافانا_كلينت_يليمينتس_رباك_رباك_جلب_رباك_داتاساورسيس` | `grafana_client.elements.rbac.Rbac.get_rbac_datasources` | دالة |
| `جرافانا_كلينت_يليمينتس_رباك_رباك_جلب_رباك_روليس_كل` | `grafana_client.elements.rbac.Rbac.get_rbac_roles_all` | دالة |
| `جرافانا_كلينت_يليمينتس_رباك_رباك_ضبط_رباك_داتاساورسيس_بويلتين_روليس` | `grafana_client.elements.rbac.Rbac.set_rbac_datasources_builtin_roles` | دالة |
| `جرافانا_كلينت_يليمينتس_رباك_رباك_ضبط_رباك_داتاساورسيس_تيمس` | `grafana_client.elements.rbac.Rbac.set_rbac_datasources_teams` | دالة |
| `جرافانا_كلينت_يليمينتس_سنابشوتس_سنابشوتس` | `grafana_client.elements.snapshots.Snapshots` | دالة |
| `جرافانا_كلينت_يليمينتس_سنابشوتس_سنابشوتس_إنشاء_جديد_سنابشوت` | `grafana_client.elements.snapshots.Snapshots.create_new_snapshot` | دالة |
| `جرافانا_كلينت_يليمينتس_سنابشوتس_سنابشوتس_احذف_سنابشوت_حسب_احذف_مفتاح` | `grafana_client.elements.snapshots.Snapshots.delete_snapshot_by_delete_key` | دالة |
| `جرافانا_كلينت_يليمينتس_سنابشوتس_سنابشوتس_احذف_سنابشوت_حسب_مفتاح` | `grafana_client.elements.snapshots.Snapshots.delete_snapshot_by_key` | دالة |
| `جرافانا_كلينت_يليمينتس_سنابشوتس_سنابشوتس_جلب_داشبورد_سنابشوتس` | `grafana_client.elements.snapshots.Snapshots.get_dashboard_snapshots` | دالة |
| `جرافانا_كلينت_يليمينتس_سنابشوتس_سنابشوتس_جلب_سنابشوت_حسب_مفتاح` | `grafana_client.elements.snapshots.Snapshots.get_snapshot_by_key` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرتش_سيرتش` | `grafana_client.elements.search.Search` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرتش_سيرتش_سيرتش_داشبوردس` | `grafana_client.elements.search.Search.search_dashboards` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت` | `grafana_client.elements.service_account.ServiceAccount` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_إنشاء` | `grafana_client.elements.service_account.ServiceAccount.create` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_إنشاء_توكين` | `grafana_client.elements.service_account.ServiceAccount.create_token` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_احذف` | `grafana_client.elements.service_account.ServiceAccount.delete` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_احذف_توكين` | `grafana_client.elements.service_account.ServiceAccount.delete_token` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_جلب` | `grafana_client.elements.service_account.ServiceAccount.get` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_جلب_توكينس` | `grafana_client.elements.service_account.ServiceAccount.get_tokens` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_حدّث` | `grafana_client.elements.service_account.ServiceAccount.update` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_سيرتش` | `grafana_client.elements.service_account.ServiceAccount.search` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_سيرتش_ستريمينج` | `grafana_client.elements.service_account.ServiceAccount.search_streaming` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_سيرتش_كل` | `grafana_client.elements.service_account.ServiceAccount.search_all` | دالة |
| `جرافانا_كلينت_يليمينتس_سيرفيك_اكاونت_سيرفيك_اكاونت_سيرتش_واحد` | `grafana_client.elements.service_account.ServiceAccount.search_one` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير` | `grafana_client.elements.folder.Folder` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير_إنشاء_فولدير` | `grafana_client.elements.folder.Folder.create_folder` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير_احذف_فولدير` | `grafana_client.elements.folder.Folder.delete_folder` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير_جلب_فولدير` | `grafana_client.elements.folder.Folder.get_folder` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير_جلب_فولدير_بيرميسيونس` | `grafana_client.elements.folder.Folder.get_folder_permissions` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير_جلب_فولدير_حسب_يد` | `grafana_client.elements.folder.Folder.get_folder_by_id` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير_جلب_كل_فولديرس` | `grafana_client.elements.folder.Folder.get_all_folders` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير_حدّث_فولدير` | `grafana_client.elements.folder.Folder.update_folder` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير_حدّث_فولدير_بيرميسيونس` | `grafana_client.elements.folder.Folder.update_folder_permissions` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير_حدّث_فولدير_بيرميسيونس_فور_وسير` | `grafana_client.elements.folder.Folder.update_folder_permissions_for_user` | دالة |
| `جرافانا_كلينت_يليمينتس_فولدير_فولدير_موف_فولدير` | `grafana_client.elements.folder.Folder.move_folder` | دالة |
| `جرافانا_كلينت_يليمينتس_ليبراريليمينت_ليبراري_يليمينت` | `grafana_client.elements.libraryelement.LibraryElement` | دالة |
| `جرافانا_كلينت_يليمينتس_ليبراريليمينت_ليبراري_يليمينت_إنشاء_ليبراري_يليمينت` | `grafana_client.elements.libraryelement.LibraryElement.create_library_element` | دالة |
| `جرافانا_كلينت_يليمينتس_ليبراريليمينت_ليبراري_يليمينت_احذف_ليبراري_يليمينت` | `grafana_client.elements.libraryelement.LibraryElement.delete_library_element` | دالة |
| `جرافانا_كلينت_يليمينتس_ليبراريليمينت_ليبراري_يليمينت_جلب_ليبراري_يليمينت` | `grafana_client.elements.libraryelement.LibraryElement.get_library_element` | دالة |
| `جرافانا_كلينت_يليمينتس_ليبراريليمينت_ليبراري_يليمينت_جلب_ليبراري_يليمينت_حسب_اسم` | `grafana_client.elements.libraryelement.LibraryElement.get_library_element_by_name` | دالة |
| `جرافانا_كلينت_يليمينتس_ليبراريليمينت_ليبراري_يليمينت_جلب_ليبراري_يليمينت_كونيكتيونس` | `grafana_client.elements.libraryelement.LibraryElement.get_library_element_connections` | دالة |
| `جرافانا_كلينت_يليمينتس_ليبراريليمينت_ليبراري_يليمينت_حدّث_ليبراري_يليمينت` | `grafana_client.elements.libraryelement.LibraryElement.update_library_element` | دالة |
| `جرافانا_كلينت_يليمينتس_ليبراريليمينت_ليبراري_يليمينت_قائمة_ليبراري_يليمينتس` | `grafana_client.elements.libraryelement.LibraryElement.list_library_elements` | دالة |
| `جرافانا_كلينت_يليمينتس_هيلث_هيلث` | `grafana_client.elements.health.Health` | دالة |
| `جرافانا_كلينت_يليمينتس_هيلث_هيلث_تشيك` | `grafana_client.elements.health.Health.check` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون` | `grafana_client.elements.organization.Organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_أضف_وسير_كورينت_ورجانيزاتيون` | `grafana_client.elements.organization.Organization.add_user_current_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_إنشاء_ورجانيزاتيون` | `grafana_client.elements.organization.Organization.create_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_احذف_وسير_كورينت_ورجانيزاتيون` | `grafana_client.elements.organization.Organization.delete_user_current_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_باتش_بريفيرينسيس` | `grafana_client.elements.organization.Organization.patch_preferences` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_جد_ورجانيزاتيون` | `grafana_client.elements.organization.Organization.find_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_جلب_بريفيرينسيس` | `grafana_client.elements.organization.Organization.get_preferences` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_جلب_كورينت_ورجانيزاتيون` | `grafana_client.elements.organization.Organization.get_current_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_جلب_كورينت_ورجانيزاتيون_وسيرس` | `grafana_client.elements.organization.Organization.get_current_organization_users` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_حدّث_بريفيرينسيس` | `grafana_client.elements.organization.Organization.update_preferences` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_حدّث_كورينت_ورجانيزاتيون` | `grafana_client.elements.organization.Organization.update_current_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيون_حدّث_وسير_كورينت_ورجانيزاتيون` | `grafana_client.elements.organization.Organization.update_user_current_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس` | `grafana_client.elements.organization.Organizations` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس_احذف_ورجانيزاتيون` | `grafana_client.elements.organization.Organizations.delete_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس_حدّث_ورجانيزاتيون` | `grafana_client.elements.organization.Organizations.update_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس_سويتش_ورجانيزاتيون` | `grafana_client.elements.organization.Organizations.switch_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس_قائمة_ورجانيزاتيون` | `grafana_client.elements.organization.Organizations.list_organization` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس_ورجانيزاتيون_بريفيرينك_جلب` | `grafana_client.elements.organization.Organizations.organization_preference_get` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس_ورجانيزاتيون_بريفيرينك_حدّث` | `grafana_client.elements.organization.Organizations.organization_preference_update` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس_ورجانيزاتيون_وسير_أضف` | `grafana_client.elements.organization.Organizations.organization_user_add` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس_ورجانيزاتيون_وسير_احذف` | `grafana_client.elements.organization.Organizations.organization_user_delete` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس_ورجانيزاتيون_وسير_حدّث` | `grafana_client.elements.organization.Organizations.organization_user_update` | دالة |
| `جرافانا_كلينت_يليمينتس_ورجانيزاتيون_ورجانيزاتيونس_ورجانيزاتيون_وسير_قائمة` | `grafana_client.elements.organization.Organizations.organization_user_list` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير` | `grafana_client.elements.user.User` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_باتش_بريفيرينسيس` | `grafana_client.elements.user.User.patch_preferences` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_تشانج_اكتوال_وسير_باسورد` | `grafana_client.elements.user.User.change_actual_user_password` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_جلب_اكتوال_وسير` | `grafana_client.elements.user.User.get_actual_user` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_جلب_اكتوال_وسير_تيمس` | `grafana_client.elements.user.User.get_actual_user_teams` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_جلب_اكتوال_وسير_ورجانيساتيونس` | `grafana_client.elements.user.User.get_actual_user_organisations` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_جلب_بريفيرينسيس` | `grafana_client.elements.user.User.get_preferences` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_حدّث_بريفيرينسيس` | `grafana_client.elements.user.User.update_preferences` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_ستار_اكتوال_وسير_داشبورد` | `grafana_client.elements.user.User.star_actual_user_dashboard` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_ستار_داشبورد` | `grafana_client.elements.user.User.star_dashboard` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_سويتش_اكتوال_وسير_ورجانيساتيون` | `grafana_client.elements.user.User.switch_actual_user_organisation` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_سويتش_وسير_ورجانيساتيون` | `grafana_client.elements.user.User.switch_user_organisation` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_ونستار_اكتوال_وسير_داشبورد` | `grafana_client.elements.user.User.unstar_actual_user_dashboard` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسير_ونستار_داشبورد` | `grafana_client.elements.user.User.unstar_dashboard` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسيرس` | `grafana_client.elements.user.Users` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسيرس_جد_وسير` | `grafana_client.elements.user.Users.find_user` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسيرس_جلب_وسير` | `grafana_client.elements.user.Users.get_user` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسيرس_جلب_وسير_تيمس` | `grafana_client.elements.user.Users.get_user_teams` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسيرس_جلب_وسير_ورجانيساتيونس` | `grafana_client.elements.user.Users.get_user_organisations` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسيرس_حدّث_وسير` | `grafana_client.elements.user.Users.update_user` | دالة |
| `جرافانا_كلينت_يليمينتس_وسير_وسيرس_سيرتش_وسيرس` | `grafana_client.elements.user.Users.search_users` | دالة |
| `جرافانا_كلينت_ابي_افتراضي_سيسيون_POOL_SIZE` | `grafana_client.api.DEFAULT_SESSION_POOL_SIZE` | ثابت |
| `جرافانا_كلينت_ابي_افتراضي_مهلة` | `grafana_client.api.DEFAULT_TIMEOUT` | ثابت |
| `جرافانا_كلينت_كلينت_افتراضي_سيسيون_POOL_SIZE` | `grafana_client.client.DEFAULT_SESSION_POOL_SIZE` | ثابت |
| `جرافانا_كلينت_كلينت_افتراضي_مهلة` | `grafana_client.client.DEFAULT_TIMEOUT` | ثابت |
| `جرافانا_كلينت_يليمينتس_داتاساورك_فيربوس` | `grafana_client.elements.datasource.VERBOSE` | ثابت |
