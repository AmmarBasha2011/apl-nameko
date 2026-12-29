Last updated: 2026-12-04

# مكتبة nameko للغة APL

مكتبة nameko للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `nameko`.

## التثبيت

```
عمار مكتبة تحميل nameko
```

أو من داخل مشروعك:

```apl
استورد nameko
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `nameko`، فلازم تكون متسطبة:

```
pip install nameko
```

## الكلمات اللي بتضيفها

**213 عنصراً عربياً** (الدوال: 155، الثوابت: 58).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `نامكو_امقب_بوبليش_بوبليشير` | `nameko.amqp.publish.Publisher` | دالة |
| `نامكو_امقب_بوبليش_بوبليشير_بوبليش` | `nameko.amqp.publish.Publisher.publish` | دالة |
| `نامكو_امقب_بوبليش_جلب_برودوسير` | `nameko.amqp.publish.get_producer` | دالة |
| `نامكو_امقب_بوبليش_جلب_كونيكتيون` | `nameko.amqp.publish.get_connection` | دالة |
| `نامكو_امقب_بوبليش_ونديليفيرابل_ميساج` | `nameko.amqp.publish.UndeliverableMessage` | دالة |
| `نامكو_ديبيندينسي_بروفيديرس_إعداد` | `nameko.dependency_providers.Config` | دالة |
| `نامكو_ديبيندينسي_بروفيديرس_إعداد_جلب_ديبيندينسي` | `nameko.dependency_providers.Config.get_dependency` | دالة |
| `نامكو_ربك_جلب_ربك_يكستشانج` | `nameko.rpc.get_rpc_exchange` | دالة |
| `نامكو_ربك_ربك` | `nameko.rpc.Rpc` | دالة |
| `نامكو_ربك_ربك_إيقاف` | `nameko.rpc.Rpc.stop` | دالة |
| `نامكو_ربك_ربك_بروكسي` | `nameko.rpc.RpcProxy` | دالة |
| `نامكو_ربك_ربك_بروكسي_جلب_ديبيندينسي` | `nameko.rpc.RpcProxy.get_dependency` | دالة |
| `نامكو_ربك_ربك_ريبلي` | `nameko.rpc.RpcReply` | دالة |
| `نامكو_ربك_ربك_ريبلي_نتيجة` | `nameko.rpc.RpcReply.result` | دالة |
| `نامكو_ربك_ربك_سيتوب` | `nameko.rpc.Rpc.setup` | دالة |
| `نامكو_ربك_ربك_كونسومير` | `nameko.rpc.RpcConsumer` | دالة |
| `نامكو_ربك_ربك_كونسومير_إيقاف` | `nameko.rpc.RpcConsumer.stop` | دالة |
| `نامكو_ربك_ربك_كونسومير_جلب_بروفيدير_فور_ميثود` | `nameko.rpc.RpcConsumer.get_provider_for_method` | دالة |
| `نامكو_ربك_ربك_كونسومير_ريكويوي_ميساج` | `nameko.rpc.RpcConsumer.requeue_message` | دالة |
| `نامكو_ربك_ربك_كونسومير_سيتوب` | `nameko.rpc.RpcConsumer.setup` | دالة |
| `نامكو_ربك_ربك_كونسومير_هاندل_ميساج` | `nameko.rpc.RpcConsumer.handle_message` | دالة |
| `نامكو_ربك_ربك_كونسومير_هاندل_نتيجة` | `nameko.rpc.RpcConsumer.handle_result` | دالة |
| `نامكو_ربك_ربك_كونسومير_ونريجيستير_بروفيدير` | `nameko.rpc.RpcConsumer.unregister_provider` | دالة |
| `نامكو_ربك_ربك_هاندل_ميساج` | `nameko.rpc.Rpc.handle_message` | دالة |
| `نامكو_ربك_ربك_هاندل_نتيجة` | `nameko.rpc.Rpc.handle_result` | دالة |
| `نامكو_ربك_ريبلي_ليستينير` | `nameko.rpc.ReplyListener` | دالة |
| `نامكو_ربك_ريبلي_ليستينير_إيقاف` | `nameko.rpc.ReplyListener.stop` | دالة |
| `نامكو_ربك_ريبلي_ليستينير_جلب_ريبلي_يفينت` | `nameko.rpc.ReplyListener.get_reply_event` | دالة |
| `نامكو_ربك_ريبلي_ليستينير_سيتوب` | `nameko.rpc.ReplyListener.setup` | دالة |
| `نامكو_ربك_ريبلي_ليستينير_هاندل_ميساج` | `nameko.rpc.ReplyListener.handle_message` | دالة |
| `نامكو_ربك_ريسبوندير` | `nameko.rpc.Responder` | دالة |
| `نامكو_ربك_ريسبوندير_سيند_ريسبونس` | `nameko.rpc.Responder.send_response` | دالة |
| `نامكو_ربك_سيرفيك_بروكسي` | `nameko.rpc.ServiceProxy` | دالة |
| `نامكو_ربك_ميثود_بروكسي` | `nameko.rpc.MethodProxy` | دالة |
| `نامكو_ربك_ميثود_بروكسي_استدعاء_اسينك` | `nameko.rpc.MethodProxy.call_async` | دالة |
| `نامكو_ستاندالون_يفينتس_جلب_يفينت_يكستشانج` | `nameko.standalone.events.get_event_exchange` | دالة |
| `نامكو_ستاندالون_يفينتس_يفينت_ديسباتشير` | `nameko.standalone.events.event_dispatcher` | دالة |
| `نامكو_سجل_هيلبيرس_ماك_تيمينج_لوجير` | `nameko.log_helpers.make_timing_logger` | دالة |
| `نامكو_سيرياليزاتيون_سيتوب` | `nameko.serialization.setup` | دالة |
| `نامكو_كلي_اكتيونس_علم_اكتيون` | `nameko.cli.actions.FlagAction` | دالة |
| `نامكو_كلي_باكدور_مين` | `nameko.cli.backdoor.main` | دالة |
| `نامكو_كلي_شو_إعداد_مين` | `nameko.cli.show_config.main` | دالة |
| `نامكو_كلي_كود_ريسينج_ينتيراكتيف_كونسول` | `nameko.cli.code.RaisingInteractiveConsole` | دالة |
| `نامكو_كلي_كود_ريسينج_ينتيراكتيف_كونسول_رونكود` | `nameko.cli.code.RaisingInteractiveConsole.runcode` | دالة |
| `نامكو_كلي_كود_ينتيراكت` | `nameko.cli.code.interact` | دالة |
| `نامكو_كلي_كوماندس_باكدور` | `nameko.cli.commands.Backdoor` | دالة |
| `نامكو_كلي_كوماندس_باكدور_مين` | `nameko.cli.commands.Backdoor.main` | دالة |
| `نامكو_كلي_كوماندس_باكدور_ينيت_بارسير` | `nameko.cli.commands.Backdoor.init_parser` | دالة |
| `نامكو_كلي_كوماندس_تيست` | `nameko.cli.commands.Test` | دالة |
| `نامكو_كلي_كوماندس_تيست_مين` | `nameko.cli.commands.Test.main` | دالة |
| `نامكو_كلي_كوماندس_تيست_ينيت_بارسير` | `nameko.cli.commands.Test.init_parser` | دالة |
| `نامكو_كلي_كوماندس_شغّل` | `nameko.cli.commands.Run` | دالة |
| `نامكو_كلي_كوماندس_شغّل_مين` | `nameko.cli.commands.Run.main` | دالة |
| `نامكو_كلي_كوماندس_شغّل_ينيت_بارسير` | `nameko.cli.commands.Run.init_parser` | دالة |
| `نامكو_كلي_كوماندس_شو_إعداد` | `nameko.cli.commands.ShowConfig` | دالة |
| `نامكو_كلي_كوماندس_شو_إعداد_مين` | `nameko.cli.commands.ShowConfig.main` | دالة |
| `نامكو_كلي_كوماندس_شو_إعداد_ينيت_بارسير` | `nameko.cli.commands.ShowConfig.init_parser` | دالة |
| `نامكو_كلي_كوماندس_شيل` | `nameko.cli.commands.Shell` | دالة |
| `نامكو_كلي_كوماندس_شيل_مين` | `nameko.cli.commands.Shell.main` | دالة |
| `نامكو_كلي_كوماندس_شيل_ينيت_بارسير` | `nameko.cli.commands.Shell.init_parser` | دالة |
| `نامكو_كلي_كوماندس_كوماند` | `nameko.cli.commands.Command` | دالة |
| `نامكو_كلي_كوماندس_كوماند_مين` | `nameko.cli.commands.Command.main` | دالة |
| `نامكو_كلي_كوماندس_كوماند_ينيت_بارسير` | `nameko.cli.commands.Command.init_parser` | دالة |
| `نامكو_كونتيكستداتا_اوث_توكين` | `nameko.contextdata.AuthToken` | دالة |
| `نامكو_كونتيكستداتا_كونتيكست_بيانات_بروفيدير` | `nameko.contextdata.ContextDataProvider` | دالة |
| `نامكو_كونتيكستداتا_كونتيكست_بيانات_بروفيدير_جلب_ديبيندينسي` | `nameko.contextdata.ContextDataProvider.get_dependency` | دالة |
| `نامكو_كونتيكستداتا_لانجواج` | `nameko.contextdata.Language` | دالة |
| `نامكو_كونتيكستداتا_وسير_اجينت` | `nameko.contextdata.UserAgent` | دالة |
| `نامكو_كونتيكستداتا_وسير_يد` | `nameko.contextdata.UserId` | دالة |
| `نامكو_ميساجينج_بوبليشير` | `nameko.messaging.Publisher` | دالة |
| `نامكو_ميساجينج_بوبليشير_جلب_ديبيندينسي` | `nameko.messaging.Publisher.get_dependency` | دالة |
| `نامكو_ميساجينج_بوبليشير_سيتوب` | `nameko.messaging.Publisher.setup` | دالة |
| `نامكو_ميساجينج_كونسومير` | `nameko.messaging.Consumer` | دالة |
| `نامكو_ميساجينج_كونسومير_إيقاف` | `nameko.messaging.Consumer.stop` | دالة |
| `نامكو_ميساجينج_كونسومير_سيتوب` | `nameko.messaging.Consumer.setup` | دالة |
| `نامكو_ميساجينج_كونسومير_هاندل_ميساج` | `nameko.messaging.Consumer.handle_message` | دالة |
| `نامكو_ميساجينج_كونسومير_هاندل_ميساج_بروسيسيد` | `nameko.messaging.Consumer.handle_message_processed` | دالة |
| `نامكو_ميساجينج_كونسومير_هاندل_نتيجة` | `nameko.messaging.Consumer.handle_result` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير` | `nameko.messaging.QueueConsumer` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_إيقاف` | `nameko.messaging.QueueConsumer.stop` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_اك_ميساج` | `nameko.messaging.QueueConsumer.ack_message` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_بدء` | `nameko.messaging.QueueConsumer.start` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_جلب_كونسوميرس` | `nameko.messaging.QueueConsumer.get_consumers` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_ريكويوي_ميساج` | `nameko.messaging.QueueConsumer.requeue_message` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_ستوبيد` | `nameko.messaging.QueueConsumerStopped` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_عند_استهلك_ريدي` | `nameko.messaging.QueueConsumer.on_consume_ready` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_عند_كونيكتيون_خطأ` | `nameko.messaging.QueueConsumer.on_connection_error` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_عند_يتيراتيون` | `nameko.messaging.QueueConsumer.on_iteration` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_كيل` | `nameko.messaging.QueueConsumer.kill` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_هاندل_ميساج` | `nameko.messaging.QueueConsumer.handle_message` | دالة |
| `نامكو_ميساجينج_كويوي_كونسومير_ونريجيستير_بروفيدير` | `nameko.messaging.QueueConsumer.unregister_provider` | دالة |
| `نامكو_ميساجينج_هيدير_ديكودير` | `nameko.messaging.HeaderDecoder` | دالة |
| `نامكو_ميساجينج_هيدير_ديكودير_ونباك_ميساج_هيديرس` | `nameko.messaging.HeaderDecoder.unpack_message_headers` | دالة |
| `نامكو_ميساجينج_هيدير_ينكودير` | `nameko.messaging.HeaderEncoder` | دالة |
| `نامكو_ميساجينج_هيدير_ينكودير_جلب_ميساج_هيديرس` | `nameko.messaging.HeaderEncoder.get_message_headers` | دالة |
| `نامكو_وتيلس_إعادة_محاولة_إعادة_محاولة` | `nameko.utils.retry.retry` | دالة |
| `نامكو_وتيلس_إعادة_محاولة_إعادة_محاولة_تأخير` | `nameko.utils.retry.RetryDelay` | دالة |
| `نامكو_وتيلس_إعادة_محاولة_إعادة_محاولة_تأخير_التالي` | `nameko.utils.retry.RetryDelay.next` | دالة |
| `نامكو_وتيلس_جلب_ريداكتيد_ارجس` | `nameko.utils.get_redacted_args` | دالة |
| `نامكو_وتيلس_سانيتيز_ورل` | `nameko.utils.sanitize_url` | دالة |
| `نامكو_وتيلس_يمبورت_فروم_مسار` | `nameko.utils.import_from_path` | دالة |
| `نامكو_يفينتس_يفينت_ديسباتشير` | `nameko.events.EventDispatcher` | دالة |
| `نامكو_يفينتس_يفينت_ديسباتشير_جلب_ديبيندينسي` | `nameko.events.EventDispatcher.get_dependency` | دالة |
| `نامكو_يفينتس_يفينت_ديسباتشير_سيتوب` | `nameko.events.EventDispatcher.setup` | دالة |
| `نامكو_يفينتس_يفينت_هاندلير` | `nameko.events.EventHandler` | دالة |
| `نامكو_يفينتس_يفينت_هاندلير_سيتوب` | `nameko.events.EventHandler.setup` | دالة |
| `نامكو_يفينتس_يفينت_هاندلير_كونفيجوراتيون_خطأ` | `nameko.events.EventHandlerConfigurationError` | دالة |
| `نامكو_يكستينسيونس_بروفيدير_كوليكتور` | `nameko.extensions.ProviderCollector` | دالة |
| `نامكو_يكستينسيونس_بروفيدير_كوليكتور_إيقاف` | `nameko.extensions.ProviderCollector.stop` | دالة |
| `نامكو_يكستينسيونس_بروفيدير_كوليكتور_انتظار_فور_بروفيديرس` | `nameko.extensions.ProviderCollector.wait_for_providers` | دالة |
| `نامكو_يكستينسيونس_بروفيدير_كوليكتور_ريجيستير_بروفيدير` | `nameko.extensions.ProviderCollector.register_provider` | دالة |
| `نامكو_يكستينسيونس_بروفيدير_كوليكتور_ونريجيستير_بروفيدير` | `nameko.extensions.ProviderCollector.unregister_provider` | دالة |
| `نامكو_يكستينسيونس_تكرار_يكستينسيونس` | `nameko.extensions.iter_extensions` | دالة |
| `نامكو_يكستينسيونس_ديبيندينسي_بروفيدير` | `nameko.extensions.DependencyProvider` | دالة |
| `نامكو_يكستينسيونس_ديبيندينسي_بروفيدير_بيند` | `nameko.extensions.DependencyProvider.bind` | دالة |
| `نامكو_يكستينسيونس_ديبيندينسي_بروفيدير_جلب_ديبيندينسي` | `nameko.extensions.DependencyProvider.get_dependency` | دالة |
| `نامكو_يكستينسيونس_ديبيندينسي_بروفيدير_وركير_تيردون` | `nameko.extensions.DependencyProvider.worker_teardown` | دالة |
| `نامكو_يكستينسيونس_ديبيندينسي_بروفيدير_وركير_سيتوب` | `nameko.extensions.DependencyProvider.worker_setup` | دالة |
| `نامكو_يكستينسيونس_ديبيندينسي_بروفيدير_وركير_نتيجة` | `nameko.extensions.DependencyProvider.worker_result` | دالة |
| `نامكو_يكستينسيونس_ريجيستير_ينتريبوينت` | `nameko.extensions.register_entrypoint` | دالة |
| `نامكو_يكستينسيونس_شاريد_يكستينسيون` | `nameko.extensions.SharedExtension` | دالة |
| `نامكو_يكستينسيونس_شاريد_يكستينسيون_بيند` | `nameko.extensions.SharedExtension.bind` | دالة |
| `نامكو_يكستينسيونس_هل_ديبيندينسي` | `nameko.extensions.is_dependency` | دالة |
| `نامكو_يكستينسيونس_هل_يكستينسيون` | `nameko.extensions.is_extension` | دالة |
| `نامكو_يكستينسيونس_هل_ينتريبوينت` | `nameko.extensions.is_entrypoint` | دالة |
| `نامكو_يكستينسيونس_يكستينسيون` | `nameko.extensions.Extension` | دالة |
| `نامكو_يكستينسيونس_يكستينسيون_إيقاف` | `nameko.extensions.Extension.stop` | دالة |
| `نامكو_يكستينسيونس_يكستينسيون_بدء` | `nameko.extensions.Extension.start` | دالة |
| `نامكو_يكستينسيونس_يكستينسيون_بيند` | `nameko.extensions.Extension.bind` | دالة |
| `نامكو_يكستينسيونس_يكستينسيون_سيتوب` | `nameko.extensions.Extension.setup` | دالة |
| `نامكو_يكستينسيونس_يكستينسيون_كيل` | `nameko.extensions.Extension.kill` | دالة |
| `نامكو_يكستينسيونس_يكستينسيون_هل_باوند` | `nameko.extensions.Extension.is_bound` | دالة |
| `نامكو_يكستينسيونس_ينتريبوينت` | `nameko.extensions.Entrypoint` | دالة |
| `نامكو_يكستينسيونس_ينتريبوينت_بيند` | `nameko.extensions.Entrypoint.bind` | دالة |
| `نامكو_يكستينسيونس_ينتريبوينت_تشيك_سيجناتور` | `nameko.extensions.Entrypoint.check_signature` | دالة |
| `نامكو_يكستينسيونس_ينتريبوينت_مزخرف` | `nameko.extensions.Entrypoint.decorator` | دالة |
| `نامكو_يكسيبتيونس_باد_ريكويست` | `nameko.exceptions.BadRequest` | دالة |
| `نامكو_يكسيبتيونس_جلب_مودول_مسار` | `nameko.exceptions.get_module_path` | دالة |
| `نامكو_يكسيبتيونس_ديسيرياليز` | `nameko.exceptions.deserialize` | دالة |
| `نامكو_يكسيبتيونس_ديسيرياليز_إلى_ينستانك` | `nameko.exceptions.deserialize_to_instance` | دالة |
| `نامكو_يكسيبتيونس_ربك_مهلة` | `nameko.exceptions.RpcTimeout` | دالة |
| `نامكو_يكسيبتيونس_ريبلي_كويوي_منتهي_ويث_بيندينج_ريبليس` | `nameko.exceptions.ReplyQueueExpiredWithPendingReplies` | دالة |
| `نامكو_يكسيبتيونس_ريموت_خطأ` | `nameko.exceptions.RemoteError` | دالة |
| `نامكو_يكسيبتيونس_ساف_فور_سيرياليزاتيون` | `nameko.exceptions.safe_for_serialization` | دالة |
| `نامكو_يكسيبتيونس_سيرياليز` | `nameko.exceptions.serialize` | دالة |
| `نامكو_يكسيبتيونس_كوماند_خطأ` | `nameko.exceptions.CommandError` | دالة |
| `نامكو_يكسيبتيونس_كونتينير_بينج_كيليد` | `nameko.exceptions.ContainerBeingKilled` | دالة |
| `نامكو_يكسيبتيونس_كونفيجوراتيون_خطأ` | `nameko.exceptions.ConfigurationError` | دالة |
| `نامكو_يكسيبتيونس_كونيكتيون_نوت_فاوند` | `nameko.exceptions.ConnectionNotFound` | دالة |
| `نامكو_يكسيبتيونس_مالفورميد_ريكويست` | `nameko.exceptions.MalformedRequest` | دالة |
| `نامكو_يكسيبتيونس_ميثود_نوت_فاوند` | `nameko.exceptions.MethodNotFound` | دالة |
| `نامكو_يكسيبتيونس_ونسيرياليزابل_قيمة_خطأ` | `nameko.exceptions.UnserializableValueError` | دالة |
| `نامكو_يكسيبتيونس_ونكنون_سيرفيك` | `nameko.exceptions.UnknownService` | دالة |
| `نامكو_يكسيبتيونس_يكستينسيون_نوت_فاوند` | `nameko.exceptions.ExtensionNotFound` | دالة |
| `نامكو_يكسيبتيونس_ينكوريكت_سيجناتور` | `nameko.exceptions.IncorrectSignature` | دالة |
| `نامكو_امقب_بوبليش_بيرسيستينت` | `nameko.amqp.publish.PERSISTENT` | ثابت |
| `نامكو_ربك_AMQP_SSL_إعداد_KEY` | `nameko.rpc.AMQP_SSL_CONFIG_KEY` | ثابت |
| `نامكو_ربك_AMQP_URI_إعداد_KEY` | `nameko.rpc.AMQP_URI_CONFIG_KEY` | ثابت |
| `نامكو_ربك_LOGIN_ميثود_إعداد_KEY` | `nameko.rpc.LOGIN_METHOD_CONFIG_KEY` | ثابت |
| `نامكو_ربك_RPC_QUEUE_تيمبلات` | `nameko.rpc.RPC_QUEUE_TEMPLATE` | ثابت |
| `نامكو_ربك_RPC_REPLY_QUEUE_TTL` | `nameko.rpc.RPC_REPLY_QUEUE_TTL` | ثابت |
| `نامكو_ربك_RPC_REPLY_QUEUE_تيمبلات` | `nameko.rpc.RPC_REPLY_QUEUE_TEMPLATE` | ثابت |
| `نامكو_ربك_RPC_يكستشانج_إعداد_KEY` | `nameko.rpc.RPC_EXCHANGE_CONFIG_KEY` | ثابت |
| `نامكو_ربك_افتراضي_سيرياليزير` | `nameko.rpc.DEFAULT_SERIALIZER` | ثابت |
| `نامكو_ربك_سيرياليزير_إعداد_KEY` | `nameko.rpc.SERIALIZER_CONFIG_KEY` | ثابت |
| `نامكو_ستاندالون_يفينتس_AMQP_SSL_إعداد_KEY` | `nameko.standalone.events.AMQP_SSL_CONFIG_KEY` | ثابت |
| `نامكو_ستاندالون_يفينتس_AMQP_URI_إعداد_KEY` | `nameko.standalone.events.AMQP_URI_CONFIG_KEY` | ثابت |
| `نامكو_ستاندالون_يفينتس_LOGIN_ميثود_إعداد_KEY` | `nameko.standalone.events.LOGIN_METHOD_CONFIG_KEY` | ثابت |
| `نامكو_ستاندالون_يفينتس_بيرسيستينت` | `nameko.standalone.events.PERSISTENT` | ثابت |
| `نامكو_سيرياليزاتيون_افتراضي_سيرياليزير` | `nameko.serialization.DEFAULT_SERIALIZER` | ثابت |
| `نامكو_سيرياليزاتيون_اكسيبت_إعداد_KEY` | `nameko.serialization.ACCEPT_CONFIG_KEY` | ثابت |
| `نامكو_سيرياليزاتيون_سيرياليزير_إعداد_KEY` | `nameko.serialization.SERIALIZER_CONFIG_KEY` | ثابت |
| `نامكو_سيرياليزاتيون_سيرياليزيرس_إعداد_KEY` | `nameko.serialization.SERIALIZERS_CONFIG_KEY` | ثابت |
| `نامكو_كونتيكستداتا_AUTH_TOKEN_كونتيكست_KEY` | `nameko.contextdata.AUTH_TOKEN_CONTEXT_KEY` | ثابت |
| `نامكو_كونتيكستداتا_USER_AGENT_كونتيكست_KEY` | `nameko.contextdata.USER_AGENT_CONTEXT_KEY` | ثابت |
| `نامكو_كونتيكستداتا_USER_ID_كونتيكست_KEY` | `nameko.contextdata.USER_ID_CONTEXT_KEY` | ثابت |
| `نامكو_كونتيكستداتا_لانجواج_كونتيكست_KEY` | `nameko.contextdata.LANGUAGE_CONTEXT_KEY` | ثابت |
| `نامكو_كونستانتس_AMQP_SSL_إعداد_KEY` | `nameko.constants.AMQP_SSL_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_AMQP_URI_إعداد_KEY` | `nameko.constants.AMQP_URI_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_AUTH_TOKEN_كونتيكست_KEY` | `nameko.constants.AUTH_TOKEN_CONTEXT_KEY` | ثابت |
| `نامكو_كونستانتس_CALL_ID_STACK_كونتيكست_KEY` | `nameko.constants.CALL_ID_STACK_CONTEXT_KEY` | ثابت |
| `نامكو_كونستانتس_LOGIN_ميثود_إعداد_KEY` | `nameko.constants.LOGIN_METHOD_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_MAX_وركيرس_إعداد_KEY` | `nameko.constants.MAX_WORKERS_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_NON_بيرسيستينت` | `nameko.constants.NON_PERSISTENT` | ثابت |
| `نامكو_كونستانتس_RPC_يكستشانج_إعداد_KEY` | `nameko.constants.RPC_EXCHANGE_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_USER_AGENT_كونتيكست_KEY` | `nameko.constants.USER_AGENT_CONTEXT_KEY` | ثابت |
| `نامكو_كونستانتس_USER_ID_كونتيكست_KEY` | `nameko.constants.USER_ID_CONTEXT_KEY` | ثابت |
| `نامكو_كونستانتس_WEB_سيرفير_إعداد_KEY` | `nameko.constants.WEB_SERVER_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_افتراضي_MAX_وركيرس` | `nameko.constants.DEFAULT_MAX_WORKERS` | ثابت |
| `نامكو_كونستانتس_افتراضي_بارينت_CALLS_تراكيد` | `nameko.constants.DEFAULT_PARENT_CALLS_TRACKED` | ثابت |
| `نامكو_كونستانتس_افتراضي_سيرياليزير` | `nameko.constants.DEFAULT_SERIALIZER` | ثابت |
| `نامكو_كونستانتس_افتراضي_هيرتبيت` | `nameko.constants.DEFAULT_HEARTBEAT` | ثابت |
| `نامكو_كونستانتس_اكسيبت_إعداد_KEY` | `nameko.constants.ACCEPT_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_بارينت_CALLS_إعداد_KEY` | `nameko.constants.PARENT_CALLS_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_بيرسيستينت` | `nameko.constants.PERSISTENT` | ثابت |
| `نامكو_كونستانتس_ترانسبورت_خيارات_إعداد_KEY` | `nameko.constants.TRANSPORT_OPTIONS_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_سيرياليزير_إعداد_KEY` | `nameko.constants.SERIALIZER_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_سيرياليزيرس_إعداد_KEY` | `nameko.constants.SERIALIZERS_CONFIG_KEY` | ثابت |
| `نامكو_كونستانتس_لانجواج_كونتيكست_KEY` | `nameko.constants.LANGUAGE_CONTEXT_KEY` | ثابت |
| `نامكو_كونستانتس_هيدير_بريفيكس` | `nameko.constants.HEADER_PREFIX` | ثابت |
| `نامكو_كونستانتس_هيرتبيت_إعداد_KEY` | `nameko.constants.HEARTBEAT_CONFIG_KEY` | ثابت |
| `نامكو_ميساجينج_AMQP_SSL_إعداد_KEY` | `nameko.messaging.AMQP_SSL_CONFIG_KEY` | ثابت |
| `نامكو_ميساجينج_AMQP_URI_إعداد_KEY` | `nameko.messaging.AMQP_URI_CONFIG_KEY` | ثابت |
| `نامكو_ميساجينج_LOGIN_ميثود_إعداد_KEY` | `nameko.messaging.LOGIN_METHOD_CONFIG_KEY` | ثابت |
| `نامكو_ميساجينج_افتراضي_هيرتبيت` | `nameko.messaging.DEFAULT_HEARTBEAT` | ثابت |
| `نامكو_ميساجينج_ترانسبورت_خيارات_إعداد_KEY` | `nameko.messaging.TRANSPORT_OPTIONS_CONFIG_KEY` | ثابت |
| `نامكو_ميساجينج_هيدير_بريفيكس` | `nameko.messaging.HEADER_PREFIX` | ثابت |
| `نامكو_ميساجينج_هيرتبيت_إعداد_KEY` | `nameko.messaging.HEARTBEAT_CONFIG_KEY` | ثابت |
| `نامكو_وتيلس_ريداكتيد` | `nameko.utils.REDACTED` | ثابت |
| `نامكو_يفينتس_برودكاست` | `nameko.events.BROADCAST` | ثابت |
| `نامكو_يفينتس_سيرفيك_POOL` | `nameko.events.SERVICE_POOL` | ثابت |
| `نامكو_يفينتس_سينجليتون` | `nameko.events.SINGLETON` | ثابت |
| `نامكو_يكستينسيونس_ينتريبوينت_يكستينسيونس_ATTR` | `nameko.extensions.ENTRYPOINT_EXTENSIONS_ATTR` | ثابت |
