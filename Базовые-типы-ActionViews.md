Все базовые ActionViews лежат [тут](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/)

### LoadingView
**Описание**: Используется для отображения загрузки  
**Код**: [LoadingView](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/LoadingView.kt)  
**Готовые реализации**:
* ещё
* ещё
* ещё

### TopLoadingView
**Описание**: Аналог и родитель EmptyContentView и NoInternetView.  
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

### ContentView
**Описание**: Кода нет, т.к. иначе пришлось бы создавать свою CustomActionView на каждую ContentView, которая отображает данные. Это может быть: RecyclerView, LinearLayout, FrameLayout, TextView и т.д.

## Создание своей реализации ActionView
**Вставить ссылку**