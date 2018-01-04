# Kivy/recycleview Memo

## ClassList

| ClassName | Description | File | SubClass |
|:---|:---|:---|:---|
| LayoutSelectionBehavior | Selection Base | uix/recycleview/layout.py | |
| RecycleLayoutManagerBehavior | Layout Base | uix/recycleview/layout.py | RecycleLayout |
| RecycleDataModelBehavior | Data Model Base | uix/recycleview/datamodel.py | RecycleDataModel |
| RecycleDataModel | DataModel Default Impl | uix/recycleview/datamodel.py | |
| RecycleDataViewBehavior | View Base | uix/recycleview/views.py | |
| RecyleDataAdapter | View Adapter Impl | uix/recycleview/views.py | |
| RecycleLayout | Layout Base2 | uix/recyclelayout.py | RecycleBoxLayout,RecycleGridLayout |
| RecycleBoxLayout | BoxLayout Impl | uix/recycleboxlayout.py | |
| RecycleGridLayout | GridLayout Impl | uix/recyclegridlayout.py | |
| RecycleViewBehavior | RecycleView Base | uix/recycleview/\_\_init\_\_.py | RecycleView |
| RecycleView | RecycleView Impl | uix/recycleview/\_\_init\_\_.py | |

## Usage

RecycleView has 3 important properties
- layout_manager
- data_model
- view_adapter

### layout_manager
layout_manager is instance of class inherit from RecycleLayoutManagerBehavior.<br>
You can choose default layout class, RecycleBoxLayout or RecycleGridLayout.<br>
If you want 'selection or multiselection' feature, let's combine it with LayoutSelectionBehavior.　Just like this:<br>

    class SelectableRecycleBoxLayout(LayoutSelectionBehavior, RecycleBoxLayout):
        pass

So you can set your layout manager as Recycleview.

    rv.add_widget(layout_manager)  # rv is instance of Recycleview

In Kv language,

    RecycleView:
        SelectableRecycleBoxLayout:
            ...

### data_model
data_model is instance of class RecycleDataModelBehavior which observe a change of raw data.<br>
You can use your customized data model,<br>

    rv.data_model = <customized model instance>

### view_adapter
view_adapter is instance of class inherit from RecycleDataAdapter.<br>
view_adapter make many view parts based from the class specified 'RecycleView.viewclass'.<br>
You can use your customised view adapter,<br>

    rv.view_adapter = <customized view adapter instance>
