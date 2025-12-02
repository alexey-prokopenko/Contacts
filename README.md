# Contacts

Android-приложение для управления контактами, построенное на современном стеке технологий с использованием Clean Architecture.

## 📱 Описание

Приложение позволяет пользователям:
- Просматривать список контактов
- Добавлять новые контакты (фамилия, имя, отчество)
- Обновлять список контактов через pull-to-refresh
- Хранить данные локально в базе данных Room

## 🛠 Технологии и библиотеки

### Основные технологии
- **Kotlin** - язык программирования
- **Jetpack Compose** - современный UI-фреймворк
- **Material Design 3** - дизайн-система
- **Room** - библиотека для работы с базой данных
- **Hilt** - dependency injection
- **Coroutines** - асинхронное программирование
- **Flow** - реактивные потоки данных

### Версии
- **Min SDK**: 29 (Android 10)
- **Target SDK**: 35
- **Compile SDK**: 35
- **Kotlin**: 2.1.0
- **AGP**: 8.9.0

### Основные зависимости
- `androidx.compose.bom:2025.03.00`
- `com.google.dagger:hilt-android:2.54`
- `androidx.room:room-runtime:2.6.1`
- `androidx.room:room-ktx:2.6.1`

## 🏗 Архитектура

Проект следует принципам **Clean Architecture** с разделением на слои:

### Слои архитектуры

1. **Domain Layer** (`domain/`)
   - Бизнес-логика приложения
   - Модели данных (`model/`)
   - Use Cases (`usecase/`)
   - Интерфейсы для сервисов и хранилищ (`service/`, `storage/`)

2. **Data Layer** (`repository/`, `database/`)
   - Реализация хранилищ данных
   - Room Database и DAO
   - Реализация сервисов

3. **Implementation Layer** (`impl/`)
   - Реализация Use Cases
   - Модули dependency injection

4. **Presentation Layer** (`ui/`)
   - Jetpack Compose UI
   - ViewModel
   - Маппинг данных в UI-модели

### Паттерны проектирования
- **MVVM** (Model-View-ViewModel)
- **Repository Pattern**
- **Use Case Pattern**
- **Dependency Injection** (Hilt)

## 📂 Структура проекта

```
app/src/main/kotlin/com/example/contacts/
├── database/              # Слой базы данных
│   ├── dao/              # Data Access Objects
│   ├── di/               # Модули DI для БД
│   ├── entity/           # Room-сущности
│   └── ExampleDatabase.kt
│
├── domain/               # Доменный слой
│   ├── model/           # Доменные модели
│   ├── service/         # Интерфейсы сервисов
│   ├── storage/         # Интерфейсы хранилищ
│   └── usecase/         # Use Cases (интерфейсы)
│
├── impl/                # Слой реализации
│   ├── di/              # Модули DI для Use Cases
│   └── usecase/         # Реализации Use Cases
│
├── repository/          # Слой репозиториев
│   ├── di/              # Модули DI для репозиториев
│   ├── service/         # Реализации сервисов
│   └── storage/         # Реализации хранилищ
│
└── ui/                  # Слой представления
    ├── main/            # Главный экран
    │   ├── component/   # UI-компоненты
    │   ├── mapper/      # Мапперы данных
    │   ├── state/       # UI-состояния
    │   ├── MainScreen.kt
    │   └── MainViewModel.kt
    ├── theme/           # Тема приложения
    ├── ExampleApplication.kt
    └── SingleActivity.kt
```

## 🎯 Основные компоненты

### Use Cases
- **GetContactsUseCase** - получение списка контактов (Flow)
- **AddContactUseCase** - добавление нового контакта
- **UpdateContactsUseCase** - обновление списка контактов

### Модели данных
- **Contact** - доменная модель контакта
  - `id: String`
  - `lastName: String`
  - `firstName: String`
  - `middleName: String?`

### База данных
- **ExampleDatabase** - Room Database
- **ContactEntity** - сущность контакта в БД
- **ContactsDao** - DAO для работы с контактами

### UI компоненты
- **MainScreen** - главный экран со списком контактов
- **ContactCard** - карточка контакта
- **AddContactDialog** - диалог добавления контакта
- **MainViewModel** - ViewModel с бизнес-логикой UI

## 🚀 Установка и запуск

### Требования
- Android Studio Hedgehog или новее
- JDK 11 или выше
- Android SDK 29+

### Шаги установки

1. Клонируйте репозиторий:
```bash
git clone <repository-url>
cd Contacts
```

2. Откройте проект в Android Studio

3. Синхронизируйте Gradle зависимости

4. Запустите приложение на эмуляторе или физическом устройстве

### Сборка проекта

```bash
./gradlew assembleDebug
```

### Установка APK

```bash
./gradlew installDebug
```

## 🗄 База данных

### Схема базы данных

Таблица `contacts`:
- `id` (String, Primary Key) - идентификатор контакта
- `last_name` (String) - фамилия
- `first_name` (String) - имя
- `middle_name` (String, nullable) - отчество

### Миграции

Схемы базы данных экспортируются в `app/src/test/assets/com.example.contacts.database.ExampleDatabase/`

## 🧪 Тестирование

Проект включает:
- Unit тесты (`test/`)
- Instrumented тесты (`androidTest/`)

Запуск тестов:
```bash
./gradlew test          # Unit тесты
./gradlew connectedAndroidTest  # Instrumented тесты
```

## 📝 Особенности реализации

- **Реактивное обновление UI**: Использование Flow для автоматического обновления списка контактов
- **Pull-to-Refresh**: Обновление списка контактов через жесты
- **Material Design 3**: Современный дизайн интерфейса
- **Clean Architecture**: Четкое разделение слоев и зависимостей
- **Dependency Injection**: Использование Hilt для управления зависимостями

## 🔧 Конфигурация

### Dependency Injection модули
- `DatabaseModule` - настройка Room Database
- `RepositoryModule` - настройка репозиториев
- `UseCasesModule` - настройка Use Cases

### Application класс
`ExampleApplication` - точка входа для Hilt, помечена аннотацией `@HiltAndroidApp`

## 📄 Лицензия

[Укажите лицензию проекта]

## 👥 Авторы

[Укажите авторов проекта]
