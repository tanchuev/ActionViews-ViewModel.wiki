Все базовые ActionViews находятся [тут](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/)

### ContentView
**Описание**: ContentView - условное обозначение любой View, которая содержит в себе содержимое экрана. ContentView и другие ActionViews, с которыми она взаимодействует, в layout должны находиться на одном и том же уровне. ContentView может содержать внутри себя другие ActionViews только в том случае, если она с ними не взаимодействует, подробнее об этом тут. Отдельного типа ContentView - нет, так как иначе пришлось бы создавать свою CustomContentView на каждую ContentView, которая отображает данные. ContentView может быть: RecyclerView, LinearLayout, FrameLayout, TextView и любой другой View.
**Логика**: логика
 Видимость ContentView контролируется другими типами ActionViews. Отдельного типа ContentView - нет, так как иначе пришлось бы создавать свою CustomActionView на каждую ContentView, которая отображает данные. Это может быть: RecyclerView, LinearLayout, FrameLayout, TextView и т.д.

### LoadingView
**Описание**: Используется для отображения загрузки, при этом видимость ContentView не будет изменена
**Код**: [LoadingView](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/LoadingView.kt)  
**Готовые реализации**:
* ещё
* ещё
* ещё

### TopLoadingView
**Описание**: Используется для отображения загрузки, в том случае, когда нужно при показе скрывать ContentView, а при скрытии показывать ContentView  
**Код**: [TopLoadingView](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/TopLoadingView.kt)  
**Готовые реализации**:
* ещё
* ещё
* ещё

### NoInternetView
**Описание**: Аналог и родитель EmptyContentView и NoInternetView.  
**Код**: [NoInternetView](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/NoInternetView.kt)  
**Готовые реализации**:
* ещё
* ещё
* ещё

### EmptyContentView
**Описание**: Аналог и родитель EmptyContentView и NoInternetView.  
**Код**: [EmptyContentView](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/EmptyContentView.kt)  
**Особенности**:
* isContentEmpty - можно установить действие по нажатию на кнопку:  
`emptyContentActionView!!.setButtonClickListener(View.OnClickListener { /*your code*/ })`  

**Готовые реализации**:
* ещё
* ещё
* ещё

### ErrorView
**Описание**: Аналог и родитель EmptyContentView и NoInternetView.  
**Код**: [ErrorView](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/ErrorView.kt)  
**Готовые реализации**:
* ещё
* ещё
* ещё

## Создание своей реализации ActionView
**Вставить ссылку**