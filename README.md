Тема 1. Классы, инкапсуляция, методы и геттеры/сеттеры
Инкапсулированный термостат: Создайте класс Thermostat с приватным полем _temperatureCelsius. Реализуйте геттер температуры в градусах Фаренгейта и сеттер с ограничением диапазона от -50 до +100 °C.
<img width="1051" height="1127" alt="1 1" src="https://github.com/user-attachments/assets/a2555548-d1c6-4044-a70d-c93ab16e0e7a" />
Счетчик шагов с защитой от скручивания: Разработайте класс Pedometer, где текущие шаги можно только увеличивать через метод addSteps(int count), а уменьшать нельзя.
<img width="1021" height="1065" alt="1 2" src="https://github.com/user-attachments/assets/0505e980-4345-4ca9-bf95-f0a9d7c6a161" />
Модель книги с расчетом времени чтения: Класс Book содержит поля названия и числа страниц. Добавьте вычисляемый геттер estimatedReadingHours, считающий время из расчета 1 страница в 2 минуты.
<img width="1026" height="1081" alt="1 3" src="https://github.com/user-attachments/assets/d61eab0f-2e8d-45c6-a345-b03f85f01bda" />
Валидатор пароля в сеттере: Класс UserCredentials с приватным паролем _passwordHash. Сеттер принимает сырую строку, проверяет ее длину ((\ge 8) символов) и сохраняет псевдо-хэш.
<img width="1034" height="1109" alt="1 4" src="https://github.com/user-attachments/assets/c2cde0cd-8a6c-4b35-a257-18f58b06a91b" />
Статический счетчик экземпляров: Добавьте в класс DeviceSession статическое поле static int activeSessionsCount, которое увеличивается при создании каждого нового объекта.
<img width="1032" height="1109" alt="1 5" src="https://github.com/user-attachments/assets/a5424b82-7795-4dd0-8ab0-fef6f77d142b" />
Тема 2. Все виды конструкторов: Named, Initializer List, Factory, Const
Именованные конструкторы цвета: Создайте класс AppColor с конструкторами AppColor.fromHex(String hex) и AppColor.fromRGBO(int r, int g, int b, double o).
<img width="1030" height="1084" alt="2 1" src="https://github.com/user-attachments/assets/4fcb44c2-dd0e-439c-8203-32abca2b7ec2" />
Константная точка на плоскости: Создайте класс const Point2D(this.x, this.y). Создайте два идентичных константных объекта и убедитесь, что identical(p1, p2) == true.
<img width="1028" height="1085" alt="2 2" src="https://github.com/user-attachments/assets/9ff5f932-9812-4aa8-9f2a-2291fa5c5434" />
Список инициализации с assert: Создайте класс Rectangle с полями ширины и высоты. В списке инициализации добавьте проверку assert(width > 0 && height > 0).
<img width="1026" height="1060" alt="2 3" src="https://github.com/user-attachments/assets/081a957a-f84d-407c-a7fa-d20ca2213b27" />
Фабричный синглтон сетевого клиента: Реализуйте класс ApiClient с фабричным конструктором factory ApiClient(), гарантированно возвращающим один и тот же приватный экземпляр.
<img width="1033" height="1081" alt="2 4" src="https://github.com/user-attachments/assets/62449b4c-2f39-415b-8c0f-c38aac93657b" />
Редирект конструктора (Redirecting constructor): Напишите класс Circle(this.radius) и именованный конструктор Circle.unit() : this(1.0);, перенаправляющий вызов на основной.
<img width="1033" height="1097" alt="2 5" src="https://github.com/user-attachments/assets/8cfb22fb-e869-4e10-af68-aad462b8fba8" />
Тема 3. Наследование (extends), полиморфизм и super
Иерархия банковских карт: Создайте базовый класс Card и наследников DebitCard (без овердрафта) и CreditCard (с лимитом овердрафта).
<img width="1031" height="1141" alt="3 1" src="https://github.com/user-attachments/assets/646dd5f6-0c98-4eca-a219-9b34f1a492f6" />
Полиморфный список виджетов: Создайте список List<BaseScreen> и в цикле вызовите метод render() для каждого элемента независимо от конкретного подтипа.
<img width="1028" height="1121" alt="3 2" src="https://github.com/user-attachments/assets/7dfa716a-8d7c-4b5a-8998-799dd1bcef73" />
Использование super-параметров (Dart 2.17+): Перепишите конструктор наследника с использованием компактного синтаксиса SubClass({required super.id, super.title});.
<img width="1031" height="1105" alt="3 3" src="https://github.com/user-attachments/assets/e090e2ca-40d5-412f-a887-c25cda2a5f2c" />
Ковариантный параметр метода (covariant): Покажите пример сужения типа аргумента в переопределенном методе подкласса с помощью ключевого слова covariant.
<img width="1024" height="1060" alt="3 4" src="https://github.com/user-attachments/assets/192f1c7e-a3af-45ee-8ba4-25d4bbd89027" />
Предотвращение переопределения через @nonVirtual: Создайте метод критической проверки лицензии в базовом классе и запретите его изменение в наследниках.
<img width="1027" height="1080" alt="3 5" src="https://github.com/user-attachments/assets/f272240d-a2b9-452a-a3f2-05bf9ae78f7e" />
Тема 4. Абстрактные классы, неявные интерфейсы (implements) и Sealed-классы
Контракт локального кэша: Объявите интерфейс StorageService с методами save(String key, String val), read(String key), delete(String key). Реализуйте класс MemoryStorageService через implements.
<img width="1032" height="1084" alt="4 1" src="https://github.com/user-attachments/assets/5f77fa87-fb35-4018-a91f-742f06fcb20d" />
Множественная реализация интерфейсов: Создайте класс SmartTv, реализующий сразу два несвязанных интерфейса: Displayable и NetworkConnectable.
<img width="1032" height="1079" alt="4 2" src="https://github.com/user-attachments/assets/6b8170cd-7a7f-4b7c-948a-bd3afe238880" />
Sealed-иерархия авторизации: Создайте sealed class AuthState с наследниками Unauthenticated, Authenticating, Authenticated(User user) и AuthFailed(String reason).
<img width="1025" height="1123" alt="4 3" src="https://github.com/user-attachments/assets/ffb1f8f6-bb87-4ed9-a051-239593142316" />
Модификатор base class: Создайте класс base class Engine, гарантирующий, что сторонние библиотеки смогут только наследовать его (extends), но не смогут реализовать его как чистый интерфейс (implements).
<img width="1026" height="1061" alt="4 4" src="https://github.com/user-attachments/assets/dc511b9f-b412-4191-9d01-0c19db40c678" />
Модификатор interface class: Создайте чистый интерфейсный контракт, исключающий прямое наследование реализации вне родной библиотеки.
<img width="874" height="1059" alt="4 5" src="https://github.com/user-attachments/assets/686df7ad-0edd-442f-8653-3b517abf4d4d" />
Тема 5. Миксины (Mixins): композиция поведения через with и on
Миксин сериализации в JSON: Создайте миксин JsonPrintable, добавляющий любому классу метод printAsJson().
<img width="1020" height="1063" alt="5 1" src="https://github.com/user-attachments/assets/0736e60d-049b-4d1d-b45c-851362cf1231" />
Ограничение миксина на ChangeNotifier: Создайте миксин AutoDisposer on ChangeNotifier, добавляющий флаг bool isDisposed и проверяющий его в методах.
<img width="1032" height="1075" alt="5 2" src="https://github.com/user-attachments/assets/73cdc0dd-1ae1-4a92-9188-aa1355e08a9e" />
Аналитический трекер кликов: Напишите миксин AnalyticsTracker с методом trackEvent(String eventName) и примените его к классу кнопки CustomButton.
<img width="1027" height="1078" alt="5 3" src="https://github.com/user-attachments/assets/96102cb7-8c62-46b3-9cfe-9eeb41596faf" />
Порядок линеаризации миксинов: Создайте класс с двумя миксинами, реализующими одинаковый метод execute(). Покажите на практике, метод какого миксина выполнится первым (принцип правого приоритета).
<img width="1028" height="1065" alt="5 4" src="https://github.com/user-attachments/assets/3a89054d-519f-4888-a7ac-bc3ebefeb867" />
Миксин кэширования вычислений: Создайте миксин MemoizationMixin, сохраняющий результаты тяжелых математических функций в словарь по строковому ключу аргументов.
<img width="1027" height="1179" alt="5 5" src="https://github.com/user-attachments/assets/e3b476a8-5490-418b-ab23-8fbeeccdac77" />
50 Смешанных заданий по ООП
Блок 1: Модели данных, DTO и конструкторы
Неизменяемая карточка товара (Immutable Product): Создайте константную модель товара с обязательными полями, расчетом цены со скидкой и валидацией неотрицательной стоимости в списке инициализации.
<img width="1027" height="1061" alt="1" src="https://github.com/user-attachments/assets/5d49c16d-927b-4b36-95de-813e26f4a408" />
Парсер профиля пользователя с безопасными дефолтами: Реализуйте конструктор User.fromJson(Map<String, dynamic> json) с обработкой отсутствующих полей и защитой от TypeError.
<img width="1027" height="1062" alt="2" src="https://github.com/user-attachments/assets/53a5892a-b168-41f5-899c-c2c9345c4d53" />
Multiton локалей приложения: Спроектируйте класс AppLocale с фабричным конструктором, возвращающим единственный экземпляр для каждого языка: AppLocale("ru"), AppLocale("en").
<img width="1029" height="1079" alt="3" src="https://github.com/user-attachments/assets/d56c75f3-e6d0-4c0f-80fb-5eeb7d8c59f2" />
Модель геоточки с парсингом строки: Класс GeoPoint с именованным конструктором GeoPoint.fromString("55.751244, 37.618423").
<img width="1030" height="1063" alt="4" src="https://github.com/user-attachments/assets/11c10118-f6da-4594-9af4-f4bc614f73e8" />
Конструктор визитки из сущности БД: Напишите фабричный конструктор ContactCard.fromDatabaseRecord(Map<String, Object?> row).
<img width="1031" height="1063" alt="5" src="https://github.com/user-attachments/assets/5d66a2a3-8ea5-4e82-8906-af61f69a6610" />
Клонирование с изменением полей (copyWith): Добавьте метод UserModel copyWith({String? name, String? avatarUrl}) для неизменяемой модели.
<img width="1028" height="1060" alt="6" src="https://github.com/user-attachments/assets/ee79835d-fd2f-47c7-b8b3-c182c37469de" />
Конструктор диапазона дат: Класс DateRange(this.start, this.end) со списком инициализации, выбрасывающим AssertionError, если дата окончания раньше даты начала.
<img width="1031" height="1082" alt="7" src="https://github.com/user-attachments/assets/2c85e7cd-e459-470e-9f7a-8aa0c3c783e5" />
DTO банковской транзакции: Класс TransactionDto с именованными конструкторами для пополнения (TransactionDto.deposit), списания (TransactionDto.withdrawal) и перевода (TransactionDto.transfer).
<img width="1028" height="1103" alt="8" src="https://github.com/user-attachments/assets/6159eccf-dd01-4118-9b6a-42416ee5e6cc" />
Парсер конфигурации окружения (Environment): Фабричный конструктор EnvConfig.fromEnvironment(), читающий флаги через const String.fromEnvironment().
<img width="1027" height="1055" alt="9" src="https://github.com/user-attachments/assets/a02dfe18-d7c6-4d15-8365-55f9c5ee97ae" />
Кастомный оператор эквивалентности: Переопределите оператор == и метод hashCode для класса CartItem на основе совпадения полей productId и selectedSize.
<img width="1028" height="1082" alt="10" src="https://github.com/user-attachments/assets/1a63e49b-9b5c-4ad1-96b5-d98bf1592e5f" />
Блок 2: Наследование и иерархия UI-компонентов
Иерархия системных уведомлений: Базовый класс InAppNotification (таймаут, заголовок) и наследники SuccessNotification, WarningNotification, CriticalAlertNotification с разным цветом и иконкой.
<img width="1026" height="1103" alt="11" src="https://github.com/user-attachments/assets/1e20dd0c-c343-4f3a-a526-00dafb7d5aa1" />
Компоненты диалоговых окон: Базовый класс BaseDialog с шаблоном отрисовки шапки и подвала, и наследник ConfirmActionDialog с кнопками «Подтвердить» и «Отмена».
<img width="1026" height="1104" alt="12" src="https://github.com/user-attachments/assets/6beb9bd7-182e-4829-a06c-0a2b513fa475" />
Иерархия медиаплееров: Базовый класс MediaPlayer (методы play(), pause(), seek()) и специализированные наследники AudioPlayer и HlsVideoPlayer.
<img width="1027" height="1083" alt="13" src="https://github.com/user-attachments/assets/6c40c965-8850-4761-a106-1879776e4a08" />
Модели сенсоров смартфона: Базовый класс HardwareSensor и подклассы AccelerometerSensor (оси X, Y, Z) и BarometerSensor (давление в гПа).
<img width="1026" height="1082" alt="14" src="https://github.com/user-attachments/assets/a20ff080-0407-48b4-a3fd-384eb652b80f" />
Система тарифов подписки: Базовый класс SubscriptionPlan и наследники MonthlyPlan, AnnualDiscountPlan (скидка 20%) и FamilyPlan (множитель цены за участников).
<img width="1028" height="1107" alt="15" src="https://github.com/user-attachments/assets/5391a1e8-648d-4b9c-a138-03b6d7740584" />
Слои графического редактора: Базовый класс CanvasLayer (прозрачность, видимость, z-index) и подклассы VectorLayer, RasterBitmapLayer, TextLayer.
<img width="1028" height="1079" alt="16" src="https://github.com/user-attachments/assets/c00734c3-9620-45e7-a991-b2023f6657b0" />
Иерархия платежных шлюзов: Базовый класс PaymentGateway с защищенным методом логирования и наследники SbpGateway (Система быстрых платежей) и BankCardGateway.
<img width="1023" height="1084" alt="17" src="https://github.com/user-attachments/assets/669518d9-8200-4eae-929d-071742a64121" />
Экраны онбординга: Базовый экран обучающего тура с кнопкой пропуска и конкретные шаги с уникальными иллюстрациями.
<img width="1026" height="1106" alt="18" src="https://github.com/user-attachments/assets/27ab105b-a4f1-4d4e-b7cf-950ae18ea126" />
Кастомная кнопка с состояниями: Базовый класс WidgetButton и подкласс AsyncLoadingButton, отображающий индикатор загрузки при активном асинхронном действии.
<img width="1023" height="1084" alt="19" src="https://github.com/user-attachments/assets/a436ec0a-f0c5-4866-a2f8-95e1bc3ab9fa" />
Иерархия логгеров приложения: Базовый класс AppLogger и подклассы ConsoleLogger (форматированный вывод в терминал) и FileCrashLogger (запись на диск).
<img width="1021" height="1085" alt="20" src="https://github.com/user-attachments/assets/1b3377eb-5c7f-4586-af27-4aaea0543ee7" />
Блок 3: Абстрактные контракты, интерфейсы и репозитории
Репозиторий каталога товаров (Repository Pattern): Объявите интерфейс ProductRepository с методами Future<List<Product>> getAll(), Future<Product> getById(int id) и создайте две реализации: NetworkProductRepository и MockProductRepository.
<img width="1019" height="1090" alt="21" src="https://github.com/user-attachments/assets/ccc61186-c923-4f36-bf17-cf52b527a483" />
Интерфейс биометрической аутентификации: Спроектируйте интерфейс BiometricAuthService с методами canAuthenticate() и authenticate(). Напишите реализацию-заглушку для тестов.
<img width="1027" height="1096" alt="22" src="https://github.com/user-attachments/assets/eab1a836-235d-4805-adb4-c923b6968bfc" />
Шифрование пользовательских данных: Интерфейс CryptoService с методами encrypt(String plainText) и decrypt(String cipherText). Реализуйте класс AesCryptoService.
<img width="1028" height="1087" alt="23" src="https://github.com/user-attachments/assets/6ce13be3-181e-417f-94b3-cb1ab4dcc32c" />
Контракт аналитического провайдера: Интерфейс AnalyticsProvider с методом logEvent(String name, Map<String, Object> params). Реализуйте множественную отправку через класс CompositeAnalyticsProvider.
<img width="1025" height="1088" alt="24" src="https://github.com/user-attachments/assets/ac8cdef9-7a49-41cd-83e8-18d72b049551" />
Интерфейс геолокатора: Спроектируйте контракт получения координат устройства с поддержкой стрима обновлений позиции Stream<GeoPoint> get positionStream.
<img width="1029" height="1072" alt="25" src="https://github.com/user-attachments/assets/0939dba7-9be0-47d5-bd2c-20361dc140ee" />
Служба локальных уведомлений: Интерфейс NotificationSender с методами отправки мгновенных и отложенных системных пушей.
<img width="1034" height="1087" alt="26" src="https://github.com/user-attachments/assets/6396a30d-80a1-48f6-9419-81869a66aa5f" />
Контракт синхронизатора баз данных: Абстрактный класс DataSyncEngine с абстрактными методами fetchRemoteDelta() и applyLocalChanges().
<img width="1028" height="1085" alt="27" src="https://github.com/user-attachments/assets/d526343f-542b-4193-9132-ab0ca5805807" />
Провайдер сетевого статуса: Интерфейс ConnectivityService с геттером bool isOnline и стримом событий потери интернета.
<img width="1027" height="1068" alt="28" src="https://github.com/user-attachments/assets/8fcf040b-7824-47be-a6e8-1c01ccb70f1f" />
Хранилище ключ-значение (KeyValueStorage): Спроектируйте интерфейс с обобщенными методами T? read<T>(String key) и Future<void> write<T>(String key, T value).
<img width="1031" height="1098" alt="29" src="https://github.com/user-attachments/assets/e928780d-d2f2-41e2-b2fe-e22772e44ba7" />
Интерфейс экспортера отчетов: Контракт ReportExporter с реализациями PdfReportExporter и ExcelReportExporter.
<img width="1032" height="1064" alt="30" src="https://github.com/user-attachments/assets/69ebc1de-a4f1-4ffd-9a5c-61eb854fba4c" />
Блок 4: Миксины и повторное использование функционала
Миксин дебаунса событий (Anti-Spam Click): Миксин DebounceMixin, предотвращающий повторный вызов одного и того же действия чаще чем раз в 500 мс.
<img width="1029" height="1088" alt="31" src="https://github.com/user-attachments/assets/358892de-fd62-4eb9-a7d4-9c4ed1e163a2" />
Миксин восстановления состояния экрана (RestorationMixin): Миксин, автоматически сохраняющий текстовые поля ввода при сворачивании приложения.
<img width="1028" height="1085" alt="32" src="https://github.com/user-attachments/assets/77206122-3287-4098-b53d-4752aa82c5ba" />
Миксин проверки сетевого соединения: Миксин NetworkAwareMixin, внедряющий в презентер экрана проверку доступности интернета перед выполнением любого запроса.
<img width="1027" height="1086" alt="33" src="https://github.com/user-attachments/assets/d3710e15-be7d-4fa4-8d91-f19dfab48ec9" />
Миксин форматирования цен и валют: Миксин CurrencyFormatterMixin, предоставляющий готовый метод преобразования чисел в красивый денежный формат.
<img width="1029" height="1064" alt="34" src="https://github.com/user-attachments/assets/d905be00-f09a-4964-91b6-dcf2c8c57b1d" />
Миксин таймера автообновления: Миксин PeriodicRefreshMixin, запускающий периодический опрос сервера каждые 30 секунд при активном экране.
<img width="1026" height="1088" alt="35" src="https://github.com/user-attachments/assets/d620b78f-d10d-44c7-8283-458d8774fba8" />
Миксин валидации паспортных данных: Миксин PassportValidationMixin с методами строгой проверки серии, номера и кода подразделения.
<img width="1026" height="1106" alt="36" src="https://github.com/user-attachments/assets/1633a45d-3675-4859-9e73-e28e973c6bfa" />
Миксин анимации затухания (FadeAnimationController): Подмешиваемый контроллер управления прозрачностью элемента от 0.0 до 1.0.
<img width="1027" height="1089" alt="37" src="https://github.com/user-attachments/assets/6fe0b63b-b83a-4891-b280-c0546bed4e0d" />
Миксин переключения темы: Миксин, предоставляющий экрану быстрый доступ к текущей цветовой палитре (темная/светлая).
<img width="1029" height="1087" alt="38" src="https://github.com/user-attachments/assets/ed68fe0f-a010-4733-8d70-2822677361c0" />
Миксин глубоких ссылок (DeepLinkHandlerMixin): Миксин, парсящий входящие URI-схемы приложения и открывающий целевые экраны.
<img width="1026" height="1087" alt="39" src="https://github.com/user-attachments/assets/835400b8-a235-4be5-898e-a5d118579542" />
Миксин аудита действий администратора: Подмешиваемый модуль, отправляющий критические действия модератора на выделенный сервер безопасности.
<img width="1027" height="1067" alt="40" src="https://github.com/user-attachments/assets/35e3b319-1bb3-496c-b7c9-a7b1002b9cdb" />
Блок 5: Современные модификаторы классов и архитектурные стейты
Sealed-состояние корзины интернет-магазина: Создайте sealed class CartState с состояниями: CartEmpty, CartLoading, CartLoaded(List<Item> items, double total), CartCheckoutError(String error). Напишите функцию обработки состояний через исчерпывающий switch.
<img width="1027" height="1110" alt="41" src="https://github.com/user-attachments/assets/22aa591f-9157-47ea-81c1-6839193f8ba2" />
Sealed-иерархия сетевого ответа (Result Pattern): Реализуйте sealed class Result<T> с подтипами Success<T>(final T data) и Failure<T>(final Exception exception).
<img width="1030" height="1089" alt="42" src="https://github.com/user-attachments/assets/2385e8c3-96f5-428d-9ebe-344b7f133b8d" />
Архитектура UI-событий экрана логина: Создайте sealed class LoginEvent с событиями LoginEmailChanged(String email), LoginPasswordChanged(String pass), LoginSubmitted.
<img width="1032" height="1105" alt="43" src="https://github.com/user-attachments/assets/81acfe3b-6633-4aef-9226-3ab0f6c64ec7" />
Модификатор final class для безопасности криптоключа: Объявите класс final class EncryptionKey, запретив любое его расширение или реализацию вне текущей библиотеки.
<img width="1028" height="1066" alt="44" src="https://github.com/user-attachments/assets/4a2a92f6-eec5-4bda-a87c-7a9c8d8a92d3" />
Модификатор interface class для публичного API SDK: Разработайте интерфейсный класс платежного терминала, запретив прямое наследование логики клиентами библиотеки.
<img width="1029" height="1068" alt="45" src="https://github.com/user-attachments/assets/bd2f3eee-5ab1-4793-b9e6-62583407010a" />
Исчерпывающий роутинг экрана через Sealed Route: Спроектируйте sealed class AppRoute для типобезопасной навигации во Flutter.
<img width="1029" height="1107" alt="46" src="https://github.com/user-attachments/assets/6e425022-9af5-409d-a419-626878f1bdb7" />
Паттерн «Команда» (Command Pattern): Создайте абстрактный класс Command с методом execute() и undo() для реализации функции отмены действий в редакторе текста.
<img width="1028" height="1087" alt="47" src="https://github.com/user-attachments/assets/08a29b27-bb40-42ec-9240-760bc6a6a55a" />
Паттерн «Строитель» (Builder): Реализуйте NotificationBuilder с цепочечными вызовами .setTitle().setBody().setIcon().build().
<img width="1029" height="1069" alt="48" src="https://github.com/user-attachments/assets/fa4608e4-7d20-43b4-8cf1-86c3b75a640a" />
Паттерн «Наблюдатель» (Observer / EventBus): Создайте легковесную шину событий с классами событий и методами подписки/отписки.
<img width="1030" height="1065" alt="49" src="https://github.com/user-attachments/assets/f1047977-0104-4c51-8137-f94567102ba3" />
Комплексный архитектурный модуль заказа такси (Production Case):
Спроектируйте sealed class TaxiOrderState (поиск машины, машина назначена, поездка, завершено, отменено).
Создайте класс заказа TaxiOrder с именованными фабричными конструкторами и списком инициализации.
Реализуйте миксины LocationTrackingMixin и FareCalculationMixin.
Напишите контроллер управления поездкой с исчерпывающим сопоставлением с шаблонами.
<img width="1025" height="1150" alt="50" src="https://github.com/user-attachments/assets/20ea8993-33cf-4441-94ae-6d3d55189a90" />




