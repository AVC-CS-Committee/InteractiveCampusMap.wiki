# RecyclerAdapter

The `RecyclerAdapter` class manages the `RecyclerView` for the `Help` activity.

## Constructor

### Paramters:

- `ArrayList<HelpItems> helpItems`
- `RecyclerViewClickListener listener`

## onCreateViewHolder

Sets the view.

### Parameters:

- `ViewGroup parent`
- `int viewType`

### Return value:

- `MyViewHolder`

## onBindViewHolder

Sets the information for the help activities.

### Parameters:

- `RecyclerAdapter.MyViewHolder holder`
- `int position`

### Return value:

- none

## getItemCount

Getter method that returns the value of `helpItems.size()`
