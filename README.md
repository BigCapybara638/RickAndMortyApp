# Rick and Morty · каталог персонажей

Android-клиент для просмотра карточек персонажей. Список поддерживает **3 совместимых фильтра** — статус, пол и вид. При недоступности API приложение может показать ранее сохранённые записи.

## Как данные попадают на экран

| Этап | Что происходит |
| --- | --- |
| Загрузка | [RickApiService.kt](app/src/main/java/com/example/rickandmortyapp/data/network/RickApiService.kt) описывает запрос Retrofit. [RickRepository.kt](app/src/main/java/com/example/rickandmortyapp/data/RickRepository.kt) извлекает персонажей из ответа и сохраняет их в Room |
| Без сети | При ошибке репозиторий читает локальные записи через [CharacterDao.kt](app/src/main/java/com/example/rickandmortyapp/data/local/CharacterDao.kt) |
| Фильтрация | [HomeViewModel.kt](app/src/main/java/com/example/rickandmortyapp/ui/home/HomeViewModel.kt) хранит исходный и отфильтрованный списки отдельно и публикует результат через `StateFlow` |
| Просмотр | [HomeAdapter.kt](app/src/main/java/com/example/rickandmortyapp/ui/home/HomeAdapter.kt) связывает данные с элементами RecyclerView, [DetailsFragment.kt](app/src/main/java/com/example/rickandmortyapp/ui/details/DetailsFragment.kt) показывает подробности |

## Сценарий проверки

Загрузите каталог с сетью, выберите статус и вид, затем сбросьте фильтры. Отключите сеть и повторите загрузку. Проверьте, что сохранённые карточки доступны. Локальная выборка ограничена уже загруженными данными.

## Запуск на Android

Откройте корень проекта в Android Studio с JDK 17 и Android SDK 36. Выберите модуль `app` и устройство с Android 7.0 (API 24) или новее. [Конфигурация сборки](app/build.gradle.kts).

Сборка debug APK из корня проекта в Windows:

```powershell
.\gradlew.bat :app:assembleDebug
```

В macOS и Linux используйте `sh gradlew :app:assembleDebug`.
