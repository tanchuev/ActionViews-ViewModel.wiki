Все базовые ActionViews находятся [тут](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/)

## ContentView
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
Исключение составляет [SwipeRefreshLayout].

* ContentView может содержать внутри себя другие ActionViews только в том случае, если она с ними не взаимодействует. Но при этом с этими ActionViews должна взаимодействовать какая-то другая ContentView. Подробнее об этом [тут](ссылка на гайд с описанием того, как использовать несколько разных ActionViews одинакового типа на одном экране).

## LoadingView
* **Строго заданный id**: loadingView  
* **Описание**: Используется для отображения загрузки, при этом видимость ContentView не будет изменена
* **Код**: [LoadingView](https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/LoadingView.kt)  
* **Готовые реализации**:
  * [SwipeRefreshLayout]

## TopLoadingView
* **Строго заданный id**: loadingView  
* **Описание**: Используется для отображения загрузки, в том случае, когда нужно при показе TopLoadingView скрывать ContentView, а при скрытии TopLoadingView показывать ContentView  
* **Код**: [TopLoadingView]  
* **Готовые реализации**:
  * [ProgressBar]

## NoInternetView
* **Строго заданный id**: noInternetView  
* **Описание**: Используется для отображения отсутствия соединения с сетью  
* **Код**: [NoInternetView] 
* **Особенности**:
  * setButtonClickListener - можно установить действие по нажатию на кнопку:  
`noInternetActionView!!.setButtonClickListener(View.OnClickListener { /*your code*/ })` 
* **Готовые реализации**:
  * [NoInternetView](https://github.com/tanchuev/ActionViews-ViewModel/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#nointernetview)

## EmptyContentView
* **Строго заданный id**: emptyContentView  
* **Описание**: Используется для отображения отсутствия данных  
* **Код**: [EmptyContentView]  
* **Особенности**:
  * isContentEmpty - внутри ViewModel вы обязаны оповестить EmptyContentView о том, что ваши данные пустые:  
`isContentEmpty.postValue(data.value!!.isEmpty())` или `isContentEmpty.value = data.value!!.isEmpty()`  
  * setButtonClickListener - можно установить действие по нажатию на кнопку:  
`noInternetActionView!!.setButtonClickListener(View.OnClickListener { /*your code*/ })`    
* **Готовые реализации**:
  * [EmptyContentView](https://github.com/tanchuev/ActionViews-ViewModel/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#emptycontentview)

## ErrorView
* **Описание**: Используется для отображения ошибок, которые не была отображены в NoInternetView или EmptyContentView. Если в NoInternetView или EmptyContentView была отображена ошибка, то в ErrorView она отображена не будет.  
* **Код**: [ErrorView]  
* **Готовые реализации**:
  * [ToastView](https://github.com/tanchuev/ActionViews-ViewModel/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#toastview)

## Создание своей реализации ActionView
**Вставить ссылку**

[SwipeRefreshLayout]: <https://github.com/tanchuev/ActionViews-ViewModel/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#swiperefreshlayout>

[ProgressBar]: <https://github.com/tanchuev/ActionViews-ViewModel/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D1%8B%D1%85-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B9-ActionViews#progressbar>

[LoadingView]: <https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/LoadingView.kt>

[TopLoadingView]: <https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/TopLoadingView.kt>

[NoInternetView]: <https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/NoInternetView.kt>

[EmptyContentView]: <https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/EmptyContentView.kt>

[ErrorView]: <https://github.com/tanchuev/ActionViews-ViewModel/blob/master/actionviews/src/main/java/com/tanchuev/actionviews/viewmodel/view/ErrorView.kt>