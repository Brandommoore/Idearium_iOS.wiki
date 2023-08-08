## Passing data View -> ViewModel

Im getting hard to remember how to pass data between View -> ViewModel

```mermaid
---
title: Paasing data View -> ViewModel 
---

classDiagram

    note for ViewModel """We call the functions into the View,
    and we pass the data of view as parameters
    of the function"""

    note for View "We need to import the ViewModel onto the view"

    class View {
        @EnvirormentObject var viewModel: ViewModel
    }

    class ViewModel {
        func function(data1: String)
    }

    View --> ViewModel : Passing data
```

So, if i need to pass a data to the ViewModel we can call the declared function (in ViewModel) on the View