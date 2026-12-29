Last updated: 2026-12-02

# مكتبة cement للغة APL

إطار تطبيقات سطر الأوامر. كلمات عربية للغة APL تلف حزمة Python الحقيقية `cement`.

## التثبيت

```
عمار مكتبة تحميل cement
```

أو من داخل مشروعك:

```apl
استورد cement
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `cement`، فلازم تكون متسطبة:

```
pip install cement
```

## الكلمات اللي بتضيفها

**268 عنصراً عربياً** (الدوال: 241، الثوابت: 27).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `سيمنت_كلي_كونتروليرس_أساس_أساس` | `cement.cli.controllers.base.Base` | دالة |
| `سيمنت_كلي_مين_سيمينت_اب` | `cement.cli.main.CementApp` | دالة |
| `سيمنت_كلي_مين_سيمينت_تيست_اب` | `cement.cli.main.CementTestApp` | دالة |
| `سيمنت_كلي_مين_مين` | `cement.cli.main.main` | دالة |
| `سيمنت_كور_إعداد_إعداد_هاندلير` | `cement.core.config.ConfigHandler` | دالة |
| `سيمنت_كور_إعداد_إعداد_هاندلير_بارس_ملف` | `cement.core.config.ConfigHandler.parse_file` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك` | `cement.core.config.ConfigInterface` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك_أضف_سيكتيون` | `cement.core.config.ConfigInterface.add_section` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك_بارس_ملف` | `cement.core.config.ConfigInterface.parse_file` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك_جلب` | `cement.core.config.ConfigInterface.get` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك_جلب_سيكتيون_قاموس` | `cement.core.config.ConfigInterface.get_section_dict` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك_جلب_سيكتيونس` | `cement.core.config.ConfigInterface.get_sections` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك_جلب_قاموس` | `cement.core.config.ConfigInterface.get_dict` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك_ضبط` | `cement.core.config.ConfigInterface.set` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك_مفاتيح` | `cement.core.config.ConfigInterface.keys` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك_ميرج` | `cement.core.config.ConfigInterface.merge` | دالة |
| `سيمنت_كور_إعداد_إعداد_ينتيرفاك_يملك_سيكتيون` | `cement.core.config.ConfigInterface.has_section` | دالة |
| `سيمنت_كور_ارج_ارجومينت_هاندلير` | `cement.core.arg.ArgumentHandler` | دالة |
| `سيمنت_كور_ارج_ارجومينت_ينتيرفاك` | `cement.core.arg.ArgumentInterface` | دالة |
| `سيمنت_كور_ارج_ارجومينت_ينتيرفاك_أضف_ارجومينت` | `cement.core.arg.ArgumentInterface.add_argument` | دالة |
| `سيمنت_كور_ارج_ارجومينت_ينتيرفاك_بارس` | `cement.core.arg.ArgumentInterface.parse` | دالة |
| `سيمنت_كور_اوتبوت_اوتبوت_هاندلير` | `cement.core.output.OutputHandler` | دالة |
| `سيمنت_كور_اوتبوت_اوتبوت_ينتيرفاك` | `cement.core.output.OutputInterface` | دالة |
| `سيمنت_كور_اوتبوت_اوتبوت_ينتيرفاك_ريندير` | `cement.core.output.OutputInterface.render` | دالة |
| `سيمنت_كور_بلوجين_بلوجين_هاندلير` | `cement.core.plugin.PluginHandler` | دالة |
| `سيمنت_كور_بلوجين_بلوجين_ينتيرفاك` | `cement.core.plugin.PluginInterface` | دالة |
| `سيمنت_كور_بلوجين_بلوجين_ينتيرفاك_جلب_ديسابليد_بلوجينس` | `cement.core.plugin.PluginInterface.get_disabled_plugins` | دالة |
| `سيمنت_كور_بلوجين_بلوجين_ينتيرفاك_جلب_لوديد_بلوجينس` | `cement.core.plugin.PluginInterface.get_loaded_plugins` | دالة |
| `سيمنت_كور_بلوجين_بلوجين_ينتيرفاك_جلب_ينابليد_بلوجينس` | `cement.core.plugin.PluginInterface.get_enabled_plugins` | دالة |
| `سيمنت_كور_بلوجين_بلوجين_ينتيرفاك_حمّل_بلوجين` | `cement.core.plugin.PluginInterface.load_plugin` | دالة |
| `سيمنت_كور_بلوجين_بلوجين_ينتيرفاك_حمّل_بلوجينس` | `cement.core.plugin.PluginInterface.load_plugins` | دالة |
| `سيمنت_كور_تيمبلات_تيمبلات_هاندلير` | `cement.core.template.TemplateHandler` | دالة |
| `سيمنت_كور_تيمبلات_تيمبلات_هاندلير_انسخ` | `cement.core.template.TemplateHandler.copy` | دالة |
| `سيمنت_كور_تيمبلات_تيمبلات_هاندلير_حمّل` | `cement.core.template.TemplateHandler.load` | دالة |
| `سيمنت_كور_تيمبلات_تيمبلات_هاندلير_ريندير` | `cement.core.template.TemplateHandler.render` | دالة |
| `سيمنت_كور_تيمبلات_تيمبلات_ينتيرفاك` | `cement.core.template.TemplateInterface` | دالة |
| `سيمنت_كور_تيمبلات_تيمبلات_ينتيرفاك_انسخ` | `cement.core.template.TemplateInterface.copy` | دالة |
| `سيمنت_كور_تيمبلات_تيمبلات_ينتيرفاك_حمّل` | `cement.core.template.TemplateInterface.load` | دالة |
| `سيمنت_كور_تيمبلات_تيمبلات_ينتيرفاك_ريندير` | `cement.core.template.TemplateInterface.render` | دالة |
| `سيمنت_كور_ديبريكاتيونس_ديبريكات` | `cement.core.deprecations.deprecate` | دالة |
| `سيمنت_كور_ذاكرة_مؤقتة_ذاكرة_مؤقتة_هاندلير` | `cement.core.cache.CacheHandler` | دالة |
| `سيمنت_كور_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ينتيرفاك` | `cement.core.cache.CacheInterface` | دالة |
| `سيمنت_كور_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ينتيرفاك_احذف` | `cement.core.cache.CacheInterface.delete` | دالة |
| `سيمنت_كور_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ينتيرفاك_بورج` | `cement.core.cache.CacheInterface.purge` | دالة |
| `سيمنت_كور_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ينتيرفاك_جلب` | `cement.core.cache.CacheInterface.get` | دالة |
| `سيمنت_كور_ذاكرة_مؤقتة_ذاكرة_مؤقتة_ينتيرفاك_ضبط` | `cement.core.cache.CacheInterface.set` | دالة |
| `سيمنت_كور_سجل_سجل_هاندلير` | `cement.core.log.LogHandler` | دالة |
| `سيمنت_كور_سجل_سجل_ينتيرفاك` | `cement.core.log.LogInterface` | دالة |
| `سيمنت_كور_سجل_سجل_ينتيرفاك_جلب_ليفيل` | `cement.core.log.LogInterface.get_level` | دالة |
| `سيمنت_كور_سجل_سجل_ينتيرفاك_خطأ` | `cement.core.log.LogInterface.error` | دالة |
| `سيمنت_كور_سجل_سجل_ينتيرفاك_ديبوج` | `cement.core.log.LogInterface.debug` | دالة |
| `سيمنت_كور_سجل_سجل_ينتيرفاك_ضبط_ليفيل` | `cement.core.log.LogInterface.set_level` | دالة |
| `سيمنت_كور_سجل_سجل_ينتيرفاك_فاتال` | `cement.core.log.LogInterface.fatal` | دالة |
| `سيمنت_كور_سجل_سجل_ينتيرفاك_معلومات` | `cement.core.log.LogInterface.info` | دالة |
| `سيمنت_كور_سجل_سجل_ينتيرفاك_وارنينج` | `cement.core.log.LogInterface.warning` | دالة |
| `سيمنت_كور_فاونداتيون_أضف_هاندلير_وفيريد_خيارات` | `cement.core.foundation.add_handler_override_options` | دالة |
| `سيمنت_كور_فاونداتيون_اب` | `cement.core.foundation.App` | دالة |
| `سيمنت_كور_فاونداتيون_اب_أضف_إعداد_دير` | `cement.core.foundation.App.add_config_dir` | دالة |
| `سيمنت_كور_فاونداتيون_اب_أضف_إعداد_ملف` | `cement.core.foundation.App.add_config_file` | دالة |
| `سيمنت_كور_فاونداتيون_اب_أضف_ارج` | `cement.core.foundation.App.add_arg` | دالة |
| `سيمنت_كور_فاونداتيون_اب_أضف_بلوجين_دير` | `cement.core.foundation.App.add_plugin_dir` | دالة |
| `سيمنت_كور_فاونداتيون_اب_أضف_تيمبلات_دير` | `cement.core.foundation.App.add_template_dir` | دالة |
| `سيمنت_كور_فاونداتيون_اب_أغلق` | `cement.core.foundation.App.close` | دالة |
| `سيمنت_كور_فاونداتيون_اب_احذف_تيمبلات_دير` | `cement.core.foundation.App.remove_template_dir` | دالة |
| `سيمنت_كور_فاونداتيون_اب_ريلود` | `cement.core.foundation.App.reload` | دالة |
| `سيمنت_كور_فاونداتيون_اب_ريندير` | `cement.core.foundation.App.render` | دالة |
| `سيمنت_كور_فاونداتيون_اب_سيتوب` | `cement.core.foundation.App.setup` | دالة |
| `سيمنت_كور_فاونداتيون_اب_شغّل` | `cement.core.foundation.App.run` | دالة |
| `سيمنت_كور_فاونداتيون_اب_شغّل_فوريفير` | `cement.core.foundation.App.run_forever` | دالة |
| `سيمنت_كور_فاونداتيون_اب_فاليدات_إعداد` | `cement.core.foundation.App.validate_config` | دالة |
| `سيمنت_كور_فاونداتيون_اب_كاتش_سيجنال` | `cement.core.foundation.App.catch_signal` | دالة |
| `سيمنت_كور_فاونداتيون_اب_مدّد` | `cement.core.foundation.App.extend` | دالة |
| `سيمنت_كور_فاونداتيون_تيست_اب` | `cement.core.foundation.TestApp` | دالة |
| `سيمنت_كور_فاونداتيون_سيمينت_سيجنال_هاندلير` | `cement.core.foundation.cement_signal_handler` | دالة |
| `سيمنت_كور_فاونداتيون_هاندلير_وفيريد` | `cement.core.foundation.handler_override` | دالة |
| `سيمنت_كور_كونترولير_كونترولير_هاندلير` | `cement.core.controller.ControllerHandler` | دالة |
| `سيمنت_كور_كونترولير_كونترولير_ينتيرفاك` | `cement.core.controller.ControllerInterface` | دالة |
| `سيمنت_كور_ميتا_ميتا` | `cement.core.meta.Meta` | دالة |
| `سيمنت_كور_ميتا_ميتا_ميكسين` | `cement.core.meta.MetaMixin` | دالة |
| `سيمنت_كور_ميل_ميل_هاندلير` | `cement.core.mail.MailHandler` | دالة |
| `سيمنت_كور_ميل_ميل_ينتيرفاك` | `cement.core.mail.MailInterface` | دالة |
| `سيمنت_كور_ميل_ميل_ينتيرفاك_سيند` | `cement.core.mail.MailInterface.send` | دالة |
| `سيمنت_كور_هاندلير_هاندلير` | `cement.core.handler.Handler` | دالة |
| `سيمنت_كور_هاندلير_هاندلير_ماناجير` | `cement.core.handler.HandlerManager` | دالة |
| `سيمنت_كور_هاندلير_هاندلير_ماناجير_جلب` | `cement.core.handler.HandlerManager.get` | دالة |
| `سيمنت_كور_هاندلير_هاندلير_ماناجير_ريجيستير` | `cement.core.handler.HandlerManager.register` | دالة |
| `سيمنت_كور_هاندلير_هاندلير_ماناجير_ريجيستيريد` | `cement.core.handler.HandlerManager.registered` | دالة |
| `سيمنت_كور_هاندلير_هاندلير_ماناجير_ريسولف` | `cement.core.handler.HandlerManager.resolve` | دالة |
| `سيمنت_كور_هاندلير_هاندلير_ماناجير_سيتوب` | `cement.core.handler.HandlerManager.setup` | دالة |
| `سيمنت_كور_هاندلير_هاندلير_ماناجير_قائمة` | `cement.core.handler.HandlerManager.list` | دالة |
| `سيمنت_كور_هوك_هوك_ماناجير` | `cement.core.hook.HookManager` | دالة |
| `سيمنت_كور_هوك_هوك_ماناجير_ديفين` | `cement.core.hook.HookManager.define` | دالة |
| `سيمنت_كور_هوك_هوك_ماناجير_ديفينيد` | `cement.core.hook.HookManager.defined` | دالة |
| `سيمنت_كور_هوك_هوك_ماناجير_ريجيستير` | `cement.core.hook.HookManager.register` | دالة |
| `سيمنت_كور_هوك_هوك_ماناجير_شغّل` | `cement.core.hook.HookManager.run` | دالة |
| `سيمنت_كور_هوك_هوك_ماناجير_قائمة` | `cement.core.hook.HookManager.list` | دالة |
| `سيمنت_كور_يكستينسيون_يكستينسيون_هاندلير` | `cement.core.extension.ExtensionHandler` | دالة |
| `سيمنت_كور_يكستينسيون_يكستينسيون_هاندلير_جلب_لوديد_يكستينسيونس` | `cement.core.extension.ExtensionHandler.get_loaded_extensions` | دالة |
| `سيمنت_كور_يكستينسيون_يكستينسيون_هاندلير_حمّل_يكستينسيون` | `cement.core.extension.ExtensionHandler.load_extension` | دالة |
| `سيمنت_كور_يكستينسيون_يكستينسيون_هاندلير_حمّل_يكستينسيونس` | `cement.core.extension.ExtensionHandler.load_extensions` | دالة |
| `سيمنت_كور_يكستينسيون_يكستينسيون_هاندلير_قائمة` | `cement.core.extension.ExtensionHandler.list` | دالة |
| `سيمنت_كور_يكستينسيون_يكستينسيون_ينتيرفاك` | `cement.core.extension.ExtensionInterface` | دالة |
| `سيمنت_كور_يكستينسيون_يكستينسيون_ينتيرفاك_حمّل_يكستينسيون` | `cement.core.extension.ExtensionInterface.load_extension` | دالة |
| `سيمنت_كور_يكستينسيون_يكستينسيون_ينتيرفاك_حمّل_يكستينسيونس` | `cement.core.extension.ExtensionInterface.load_extensions` | دالة |
| `سيمنت_كور_يكسك_فراميورك_خطأ` | `cement.core.exc.FrameworkError` | دالة |
| `سيمنت_كور_يكسك_كاوغت_سيجنال` | `cement.core.exc.CaughtSignal` | دالة |
| `سيمنت_كور_يكسك_ينتيرفاك_خطأ` | `cement.core.exc.InterfaceError` | دالة |
| `سيمنت_كور_ينتيرفاك_ينتيرفاك` | `cement.core.interface.Interface` | دالة |
| `سيمنت_كور_ينتيرفاك_ينتيرفاك_ماناجير` | `cement.core.interface.InterfaceManager` | دالة |
| `سيمنت_كور_ينتيرفاك_ينتيرفاك_ماناجير_جلب` | `cement.core.interface.InterfaceManager.get` | دالة |
| `سيمنت_كور_ينتيرفاك_ينتيرفاك_ماناجير_ديفين` | `cement.core.interface.InterfaceManager.define` | دالة |
| `سيمنت_كور_ينتيرفاك_ينتيرفاك_ماناجير_ديفينيد` | `cement.core.interface.InterfaceManager.defined` | دالة |
| `سيمنت_كور_ينتيرفاك_ينتيرفاك_ماناجير_قائمة` | `cement.core.interface.InterfaceManager.list` | دالة |
| `سيمنت_وتيلس_شيل_برومبت` | `cement.utils.shell.Prompt` | دالة |
| `سيمنت_وتيلس_شيل_برومبت_بروسيس_ينبوت` | `cement.utils.shell.Prompt.process_input` | دالة |
| `سيمنت_وتيلس_شيل_برومبت_برومبت` | `cement.utils.shell.Prompt.prompt` | دالة |
| `سيمنت_وتيلس_شيل_سباون` | `cement.utils.shell.spawn` | دالة |
| `سيمنت_وتيلس_شيل_سباون_بروسيس` | `cement.utils.shell.spawn_process` | دالة |
| `سيمنت_وتيلس_شيل_سباون_ثريد` | `cement.utils.shell.spawn_thread` | دالة |
| `سيمنت_وتيلس_شيل_كمد` | `cement.utils.shell.cmd` | دالة |
| `سيمنت_وتيلس_شيل_يكسيك_كمد` | `cement.utils.shell.exec_cmd` | دالة |
| `سيمنت_وتيلس_شيل_يكسيك_كمد_2` | `cement.utils.shell.exec_cmd2` | دالة |
| `سيمنت_وتيلس_فس_ابسباث` | `cement.utils.fs.abspath` | دالة |
| `سيمنت_وتيلس_فس_اربط` | `cement.utils.fs.join` | دالة |
| `سيمنت_وتيلس_فس_اربط_يكسيستس` | `cement.utils.fs.join_exists` | دالة |
| `سيمنت_وتيلس_فس_باكوب` | `cement.utils.fs.backup` | دالة |
| `سيمنت_وتيلس_فس_تمب` | `cement.utils.fs.Tmp` | دالة |
| `سيمنت_وتيلس_فس_تمب_احذف` | `cement.utils.fs.Tmp.remove` | دالة |
| `سيمنت_وتيلس_فس_ينسور_بارينت_دير_يكسيستس` | `cement.utils.fs.ensure_parent_dir_exists` | دالة |
| `سيمنت_وتيلس_فس_ينسور_دير_يكسيستس` | `cement.utils.fs.ensure_dir_exists` | دالة |
| `سيمنت_وتيلس_فيرسيون_جلب_جيت_تشانجيسيت` | `cement.utils.version.get_git_changeset` | دالة |
| `سيمنت_وتيلس_فيرسيون_جلب_فيرسيون` | `cement.utils.version.get_version` | دالة |
| `سيمنت_وتيلس_فيرسيون_جلب_فيرسيون_بانير` | `cement.utils.version.get_version_banner` | دالة |
| `سيمنت_وتيلس_ميسك_راندو` | `cement.utils.misc.rando` | دالة |
| `سيمنت_وتيلس_ميسك_مينيمال_لوجير` | `cement.utils.misc.MinimalLogger` | دالة |
| `سيمنت_وتيلس_ميسك_مينيمال_لوجير_2` | `cement.utils.misc.minimal_logger` | دالة |
| `سيمنت_وتيلس_ميسك_مينيمال_لوجير_خطأ` | `cement.utils.misc.MinimalLogger.error` | دالة |
| `سيمنت_وتيلس_ميسك_مينيمال_لوجير_ديبوج` | `cement.utils.misc.MinimalLogger.debug` | دالة |
| `سيمنت_وتيلس_ميسك_مينيمال_لوجير_فاتال` | `cement.utils.misc.MinimalLogger.fatal` | دالة |
| `سيمنت_وتيلس_ميسك_مينيمال_لوجير_معلومات` | `cement.utils.misc.MinimalLogger.info` | دالة |
| `سيمنت_وتيلس_ميسك_مينيمال_لوجير_وارنينج` | `cement.utils.misc.MinimalLogger.warning` | دالة |
| `سيمنت_وتيلس_ميسك_وراب` | `cement.utils.misc.wrap` | دالة |
| `سيمنت_وتيلس_ميسك_يس_صحيح` | `cement.utils.misc.is_true` | دالة |
| `سيمنت_وتيلس_ميسك_ينيت_ديفاولتس` | `cement.utils.misc.init_defaults` | دالة |
| `سيمنت_يكست_يكست_ارجبارس_ارجبارس_ارجومينت_هاندلير` | `cement.ext.ext_argparse.ArgparseArgumentHandler` | دالة |
| `سيمنت_يكست_يكست_ارجبارس_ارجبارس_ارجومينت_هاندلير_أضف_ارجومينت` | `cement.ext.ext_argparse.ArgparseArgumentHandler.add_argument` | دالة |
| `سيمنت_يكست_يكست_ارجبارس_ارجبارس_ارجومينت_هاندلير_بارس` | `cement.ext.ext_argparse.ArgparseArgumentHandler.parse` | دالة |
| `سيمنت_يكست_يكست_ارجبارس_ارجبارس_كونترولير` | `cement.ext.ext_argparse.ArgparseController` | دالة |
| `سيمنت_يكست_يكست_ارجبارس_حمّل` | `cement.ext.ext_argparse.load` | دالة |
| `سيمنت_يكست_يكست_ارجبارس_كوماند_ميتا` | `cement.ext.ext_argparse.CommandMeta` | دالة |
| `سيمنت_يكست_يكست_ارجبارس_يكسبوس` | `cement.ext.ext_argparse.expose` | دالة |
| `سيمنت_يكست_يكست_الارم_الارم_ماناجير` | `cement.ext.ext_alarm.AlarmManager` | دالة |
| `سيمنت_يكست_يكست_الارم_الارم_ماناجير_إيقاف` | `cement.ext.ext_alarm.AlarmManager.stop` | دالة |
| `سيمنت_يكست_يكست_الارم_الارم_ماناجير_ضبط` | `cement.ext.ext_alarm.AlarmManager.set` | دالة |
| `سيمنت_يكست_يكست_الارم_الارم_هاندلير` | `cement.ext.ext_alarm.alarm_handler` | دالة |
| `سيمنت_يكست_يكست_الارم_حمّل` | `cement.ext.ext_alarm.load` | دالة |
| `سيمنت_يكست_يكست_برينت_برينت_اوتبوت_هاندلير` | `cement.ext.ext_print.PrintOutputHandler` | دالة |
| `سيمنت_يكست_يكست_برينت_برينت_اوتبوت_هاندلير_ريندير` | `cement.ext.ext_print.PrintOutputHandler.render` | دالة |
| `سيمنت_يكست_يكست_برينت_برينت_قاموس_اوتبوت_هاندلير` | `cement.ext.ext_print.PrintDictOutputHandler` | دالة |
| `سيمنت_يكست_يكست_برينت_برينت_قاموس_اوتبوت_هاندلير_ريندير` | `cement.ext.ext_print.PrintDictOutputHandler.render` | دالة |
| `سيمنت_يكست_يكست_برينت_حمّل` | `cement.ext.ext_print.load` | دالة |
| `سيمنت_يكست_يكست_برينت_مدّد_برينت` | `cement.ext.ext_print.extend_print` | دالة |
| `سيمنت_يكست_يكست_بلوجين_حمّل` | `cement.ext.ext_plugin.load` | دالة |
| `سيمنت_يكست_يكست_بلوجين_سيمينت_بلوجين_هاندلير` | `cement.ext.ext_plugin.CementPluginHandler` | دالة |
| `سيمنت_يكست_يكست_بلوجين_سيمينت_بلوجين_هاندلير_جلب_ديسابليد_بلوجينس` | `cement.ext.ext_plugin.CementPluginHandler.get_disabled_plugins` | دالة |
| `سيمنت_يكست_يكست_بلوجين_سيمينت_بلوجين_هاندلير_جلب_لوديد_بلوجينس` | `cement.ext.ext_plugin.CementPluginHandler.get_loaded_plugins` | دالة |
| `سيمنت_يكست_يكست_بلوجين_سيمينت_بلوجين_هاندلير_جلب_ينابليد_بلوجينس` | `cement.ext.ext_plugin.CementPluginHandler.get_enabled_plugins` | دالة |
| `سيمنت_يكست_يكست_بلوجين_سيمينت_بلوجين_هاندلير_حمّل_بلوجين` | `cement.ext.ext_plugin.CementPluginHandler.load_plugin` | دالة |
| `سيمنت_يكست_يكست_بلوجين_سيمينت_بلوجين_هاندلير_حمّل_بلوجينس` | `cement.ext.ext_plugin.CementPluginHandler.load_plugins` | دالة |
| `سيمنت_يكست_يكست_تسجيل_أضف_تسجيل_ارجومينتس` | `cement.ext.ext_logging.add_logging_arguments` | دالة |
| `سيمنت_يكست_يكست_تسجيل_تسجيل_سجل_هاندلير` | `cement.ext.ext_logging.LoggingLogHandler` | دالة |
| `سيمنت_يكست_يكست_تسجيل_تسجيل_سجل_هاندلير_امسح_لوجيرس` | `cement.ext.ext_logging.LoggingLogHandler.clear_loggers` | دالة |
| `سيمنت_يكست_يكست_تسجيل_تسجيل_سجل_هاندلير_جلب_ليفيل` | `cement.ext.ext_logging.LoggingLogHandler.get_level` | دالة |
| `سيمنت_يكست_يكست_تسجيل_تسجيل_سجل_هاندلير_خطأ` | `cement.ext.ext_logging.LoggingLogHandler.error` | دالة |
| `سيمنت_يكست_يكست_تسجيل_تسجيل_سجل_هاندلير_ديبوج` | `cement.ext.ext_logging.LoggingLogHandler.debug` | دالة |
| `سيمنت_يكست_يكست_تسجيل_تسجيل_سجل_هاندلير_ضبط_ليفيل` | `cement.ext.ext_logging.LoggingLogHandler.set_level` | دالة |
| `سيمنت_يكست_يكست_تسجيل_تسجيل_سجل_هاندلير_فاتال` | `cement.ext.ext_logging.LoggingLogHandler.fatal` | دالة |
| `سيمنت_يكست_يكست_تسجيل_تسجيل_سجل_هاندلير_كريتيكال` | `cement.ext.ext_logging.LoggingLogHandler.critical` | دالة |
| `سيمنت_يكست_يكست_تسجيل_تسجيل_سجل_هاندلير_معلومات` | `cement.ext.ext_logging.LoggingLogHandler.info` | دالة |
| `سيمنت_يكست_يكست_تسجيل_تسجيل_سجل_هاندلير_وارنينج` | `cement.ext.ext_logging.LoggingLogHandler.warning` | دالة |
| `سيمنت_يكست_يكست_تسجيل_حمّل` | `cement.ext.ext_logging.load` | دالة |
| `سيمنت_يكست_يكست_تسجيل_هاندل_تسجيل_ارجومينتس` | `cement.ext.ext_logging.handle_logging_arguments` | دالة |
| `سيمنت_يكست_يكست_جسون_جسون_إعداد_هاندلير` | `cement.ext.ext_json.JsonConfigHandler` | دالة |
| `سيمنت_يكست_يكست_جسون_جسون_اوتبوت_هاندلير` | `cement.ext.ext_json.JsonOutputHandler` | دالة |
| `سيمنت_يكست_يكست_جسون_جسون_اوتبوت_هاندلير_ريندير` | `cement.ext.ext_json.JsonOutputHandler.render` | دالة |
| `سيمنت_يكست_يكست_جسون_حمّل` | `cement.ext.ext_json.load` | دالة |
| `سيمنت_يكست_يكست_جسون_سوبريس_اوتبوت_بعد_ريندير` | `cement.ext.ext_json.suppress_output_after_render` | دالة |
| `سيمنت_يكست_يكست_جسون_سوبريس_اوتبوت_قبل_شغّل` | `cement.ext.ext_json.suppress_output_before_run` | دالة |
| `سيمنت_يكست_يكست_جسون_ونسوبريس_اوتبوت_قبل_ريندير` | `cement.ext.ext_json.unsuppress_output_before_render` | دالة |
| `سيمنت_يكست_يكست_جينجا_2_جينجا_2_اوتبوت_هاندلير` | `cement.ext.ext_jinja2.Jinja2OutputHandler` | دالة |
| `سيمنت_يكست_يكست_جينجا_2_جينجا_2_اوتبوت_هاندلير_ريندير` | `cement.ext.ext_jinja2.Jinja2OutputHandler.render` | دالة |
| `سيمنت_يكست_يكست_جينجا_2_جينجا_2_تيمبلات_هاندلير` | `cement.ext.ext_jinja2.Jinja2TemplateHandler` | دالة |
| `سيمنت_يكست_يكست_جينجا_2_جينجا_2_تيمبلات_هاندلير_حمّل` | `cement.ext.ext_jinja2.Jinja2TemplateHandler.load` | دالة |
| `سيمنت_يكست_يكست_جينجا_2_جينجا_2_تيمبلات_هاندلير_ريندير` | `cement.ext.ext_jinja2.Jinja2TemplateHandler.render` | دالة |
| `سيمنت_يكست_يكست_جينجا_2_حمّل` | `cement.ext.ext_jinja2.load` | دالة |
| `سيمنت_يكست_يكست_جينيرات_جينيرات` | `cement.ext.ext_generate.Generate` | دالة |
| `سيمنت_يكست_يكست_جينيرات_جينيرات_تيمبلات_مجرد_أساس` | `cement.ext.ext_generate.GenerateTemplateAbstractBase` | دالة |
| `سيمنت_يكست_يكست_جينيرات_حمّل` | `cement.ext.ext_generate.load` | دالة |
| `سيمنت_يكست_يكست_جينيرات_سيتوب_تيمبلات_عناصر` | `cement.ext.ext_generate.setup_template_items` | دالة |
| `سيمنت_يكست_يكست_دايمون_حمّل` | `cement.ext.ext_daemon.load` | دالة |
| `سيمنت_يكست_يكست_دايمون_دايمونيز` | `cement.ext.ext_daemon.daemonize` | دالة |
| `سيمنت_يكست_يكست_دايمون_كلينوب` | `cement.ext.ext_daemon.cleanup` | دالة |
| `سيمنت_يكست_يكست_دايمون_مدّد_اب` | `cement.ext.ext_daemon.extend_app` | دالة |
| `سيمنت_يكست_يكست_دايمون_ينفيرونمينت` | `cement.ext.ext_daemon.Environment` | دالة |
| `سيمنت_يكست_يكست_دايمون_ينفيرونمينت_دايمونيز` | `cement.ext.ext_daemon.Environment.daemonize` | دالة |
| `سيمنت_يكست_يكست_دايمون_ينفيرونمينت_سويتش` | `cement.ext.ext_daemon.Environment.switch` | دالة |
| `سيمنت_يكست_يكست_دومي_حمّل` | `cement.ext.ext_dummy.load` | دالة |
| `سيمنت_يكست_يكست_دومي_دومي_اوتبوت_هاندلير` | `cement.ext.ext_dummy.DummyOutputHandler` | دالة |
| `سيمنت_يكست_يكست_دومي_دومي_اوتبوت_هاندلير_ريندير` | `cement.ext.ext_dummy.DummyOutputHandler.render` | دالة |
| `سيمنت_يكست_يكست_دومي_دومي_تيمبلات_هاندلير` | `cement.ext.ext_dummy.DummyTemplateHandler` | دالة |
| `سيمنت_يكست_يكست_دومي_دومي_تيمبلات_هاندلير_انسخ` | `cement.ext.ext_dummy.DummyTemplateHandler.copy` | دالة |
| `سيمنت_يكست_يكست_دومي_دومي_تيمبلات_هاندلير_ريندير` | `cement.ext.ext_dummy.DummyTemplateHandler.render` | دالة |
| `سيمنت_يكست_يكست_دومي_دومي_ميل_هاندلير` | `cement.ext.ext_dummy.DummyMailHandler` | دالة |
| `سيمنت_يكست_يكست_دومي_دومي_ميل_هاندلير_سيند` | `cement.ext.ext_dummy.DummyMailHandler.send` | دالة |
| `سيمنت_يكست_يكست_سكروب_حمّل` | `cement.ext.ext_scrub.load` | دالة |
| `سيمنت_يكست_يكست_سكروب_سكروب_اوتبوت` | `cement.ext.ext_scrub.scrub_output` | دالة |
| `سيمنت_يكست_يكست_سكروب_سكروب_كونترولير` | `cement.ext.ext_scrub.ScrubController` | دالة |
| `سيمنت_يكست_يكست_سكروب_مدّد_سكروب` | `cement.ext.ext_scrub.extend_scrub` | دالة |
| `سيمنت_يكست_يكست_سمتب_SMTP_ميل_هاندلير` | `cement.ext.ext_smtp.SMTPMailHandler` | دالة |
| `سيمنت_يكست_يكست_سمتب_SMTP_ميل_هاندلير_سيند` | `cement.ext.ext_smtp.SMTPMailHandler.send` | دالة |
| `سيمنت_يكست_يكست_سمتب_حمّل` | `cement.ext.ext_smtp.load` | دالة |
| `سيمنت_يكست_يكست_كولورلوج_حمّل` | `cement.ext.ext_colorlog.load` | دالة |
| `سيمنت_يكست_يكست_كولورلوج_كولور_سجل_هاندلير` | `cement.ext.ext_colorlog.ColorLogHandler` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_إعداد_بارسير_إعداد_هاندلير` | `cement.ext.ext_configparser.ConfigParserConfigHandler` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_إعداد_بارسير_إعداد_هاندلير_أضف_سيكتيون` | `cement.ext.ext_configparser.ConfigParserConfigHandler.add_section` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_إعداد_بارسير_إعداد_هاندلير_جلب` | `cement.ext.ext_configparser.ConfigParserConfigHandler.get` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_إعداد_بارسير_إعداد_هاندلير_جلب_سيكتيون_قاموس` | `cement.ext.ext_configparser.ConfigParserConfigHandler.get_section_dict` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_إعداد_بارسير_إعداد_هاندلير_جلب_سيكتيونس` | `cement.ext.ext_configparser.ConfigParserConfigHandler.get_sections` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_إعداد_بارسير_إعداد_هاندلير_جلب_قاموس` | `cement.ext.ext_configparser.ConfigParserConfigHandler.get_dict` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_إعداد_بارسير_إعداد_هاندلير_ضبط` | `cement.ext.ext_configparser.ConfigParserConfigHandler.set` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_إعداد_بارسير_إعداد_هاندلير_مفاتيح` | `cement.ext.ext_configparser.ConfigParserConfigHandler.keys` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_إعداد_بارسير_إعداد_هاندلير_ميرج` | `cement.ext.ext_configparser.ConfigParserConfigHandler.merge` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_إعداد_بارسير_إعداد_هاندلير_يملك_سيكتيون` | `cement.ext.ext_configparser.ConfigParserConfigHandler.has_section` | دالة |
| `سيمنت_يكست_يكست_كونفيجبارسير_حمّل` | `cement.ext.ext_configparser.load` | دالة |
| `سيمنت_يكست_يكست_يامل_حمّل` | `cement.ext.ext_yaml.load` | دالة |
| `سيمنت_يكست_يكست_يامل_سوبريس_اوتبوت_بعد_ريندير` | `cement.ext.ext_yaml.suppress_output_after_render` | دالة |
| `سيمنت_يكست_يكست_يامل_سوبريس_اوتبوت_قبل_شغّل` | `cement.ext.ext_yaml.suppress_output_before_run` | دالة |
| `سيمنت_يكست_يكست_يامل_ونسوبريس_اوتبوت_قبل_ريندير` | `cement.ext.ext_yaml.unsuppress_output_before_render` | دالة |
| `سيمنت_يكست_يكست_يامل_يامل_إعداد_هاندلير` | `cement.ext.ext_yaml.YamlConfigHandler` | دالة |
| `سيمنت_يكست_يكست_يامل_يامل_اوتبوت_هاندلير` | `cement.ext.ext_yaml.YamlOutputHandler` | دالة |
| `سيمنت_يكست_يكست_يامل_يامل_اوتبوت_هاندلير_ريندير` | `cement.ext.ext_yaml.YamlOutputHandler.render` | دالة |
| `سيمنت_كلي_كونتروليرس_أساس_بانير` | `cement.cli.controllers.base.BANNER` | ثابت |
| `سيمنت_كور_فاونداتيون_TYPE_تشيكينج` | `cement.core.foundation.TYPE_CHECKING` | ثابت |
| `سيمنت_كور_ميل_TYPE_تشيكينج` | `cement.core.mail.TYPE_CHECKING` | ثابت |
| `سيمنت_كور_هاندلير_TYPE_تشيكينج` | `cement.core.handler.TYPE_CHECKING` | ثابت |
| `سيمنت_كور_هوك_TYPE_تشيكينج` | `cement.core.hook.TYPE_CHECKING` | ثابت |
| `سيمنت_كور_يكستينسيون_TYPE_تشيكينج` | `cement.core.extension.TYPE_CHECKING` | ثابت |
| `سيمنت_كور_ينتيرفاك_TYPE_تشيكينج` | `cement.core.interface.TYPE_CHECKING` | ثابت |
| `سيمنت_وتيلس_شيل_PIPE` | `cement.utils.shell.PIPE` | ثابت |
| `سيمنت_وتيلس_فس_HOME_DIR` | `cement.utils.fs.HOME_DIR` | ثابت |
| `سيمنت_يكست_يكست_ارجبارس_TYPE_تشيكينج` | `cement.ext.ext_argparse.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_ارجبارس_سوبريس` | `cement.ext.ext_argparse.SUPPRESS` | ثابت |
| `سيمنت_يكست_يكست_الارم_TYPE_تشيكينج` | `cement.ext.ext_alarm.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_برينت_TYPE_تشيكينج` | `cement.ext.ext_print.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_بلوجين_TYPE_تشيكينج` | `cement.ext.ext_plugin.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_تسجيل_TYPE_تشيكينج` | `cement.ext.ext_logging.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_جسون_TYPE_تشيكينج` | `cement.ext.ext_json.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_جينجا_2_TYPE_تشيكينج` | `cement.ext.ext_jinja2.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_جينيرات_TYPE_تشيكينج` | `cement.ext.ext_generate.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_دايمون_TYPE_تشيكينج` | `cement.ext.ext_daemon.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_دومي_TYPE_تشيكينج` | `cement.ext.ext_dummy.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_سكروب_TYPE_تشيكينج` | `cement.ext.ext_scrub.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_سمتب_QP` | `cement.ext.ext_smtp.QP` | ثابت |
| `سيمنت_يكست_يكست_سمتب_TYPE_تشيكينج` | `cement.ext.ext_smtp.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_سمتب_باسي64` | `cement.ext.ext_smtp.BASE64` | ثابت |
| `سيمنت_يكست_يكست_كولورلوج_TYPE_تشيكينج` | `cement.ext.ext_colorlog.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_كونفيجبارسير_TYPE_تشيكينج` | `cement.ext.ext_configparser.TYPE_CHECKING` | ثابت |
| `سيمنت_يكست_يكست_يامل_TYPE_تشيكينج` | `cement.ext.ext_yaml.TYPE_CHECKING` | ثابت |
