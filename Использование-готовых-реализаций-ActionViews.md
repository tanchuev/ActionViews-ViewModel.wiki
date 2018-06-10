Все готовые реализации ActionViews вы можете посмотреть [тут](ссылка).

## Использование
Ниже приводятся инструкции по использованию готовых реализаций ActionViews
### EmptyContentView
**Родитель**: EmptyContentView
**Как выглядит**: **вставить картинку. картинка хранится в этом же репозитории, но не в библиотеке**
**Добавление в layout**:
* ```sh
пример кода
```
**Атрибуты View**:
* `app:buttonText="@string/yourButtonText"`
* `app:icon="@drawable/ic_no_internet"`
* `app:text="@string/errorNoInternet"`
**Особенности**:
* setButtonClickListener - можно установить действие по нажатию на кнопку:  
`пример кода`

## NoInternetView
Родитель: NoInternetView
## ProgressBar
Родитель: LoadingView
## SimplePlaceholderView
Родитель: EmptyContentView
## SwipeRefreshLayout
Родитель: EmptyContentView
## ToastView
Родитель: EmptyContentView