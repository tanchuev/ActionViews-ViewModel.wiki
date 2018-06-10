Все базовые ActionViews находятся [тут](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/)

### ContentView
* **Строго заданный id**: contentView  
* **Видимость**: Видимость ContentView контролируется другими типами ActionViews.  
* **ContentView** - условное обозначение любой [android.view.View](https://developer.android.com/reference/android/view/View), в которой отображаются данные. Это может быть:
  * `RecyclerView`
  * `LinearLayout` 
  * `FrameLayout`
  * `TextView`
  * `ImageView`
  * или любая другая View.
* ContentView и другие ActionViews, с которыми взаимодействует ContentView, должны находиться на одном и том же уровне:
```xml
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <include layout="@layout/w_simple_no_internet_view" />

    <include layout="@layout/w_simple_empty_view" />

    <tanchuev.actionviews.viewmodel.widget.ProgressBar
        android:id="@+id/loadingView"
        style="?android:attr/progressBarStyleHorizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:indeterminate="true"
        android:visibility="gone"
        app:progressColor="@color/black"
        tools:visibility="visible" />

    <ScrollView
        android:id="@+id/contentView"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">
        <!-- some views for show data -->
    </ScrollView>

    <!-- also you can add some views outside ContentView -->
</FrameLayout>
```
Исключение составляет [SwipeRefreshLayout](https://github.com/tanchuev/ActionViews-ViewModel/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#swiperefreshlayout).

* ContentView может содержать внутри себя другие ActionViews только в том случае, если она с ними не взаимодействует. Но при этом с этими ActionViews должна взаимодействовать какая-то другая ContentView. Подробнее об этом [тут](ссылка на гайд с описанием того, как использовать несколько разных ActionViews одинакового типа на одном экране).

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