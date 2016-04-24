RecyclerViewAdapter is important but it can be reused and transparent. All event listeners in ItemViewHolder can be replaced with MVVM Event Dispatcher. 

```java
public class TasksFragment extends MVVMFragment {

  private RecyclerView.Adapter mAdapter;

  private TasksFragmentBinding mBinding;

  private TasksViewModel mViewModel;

  @Override
  public void onCreateView() {
    super.onCreateView();

    mAdapter = new RecyclerViewBindingAdapter<Task, TaskItemViewHolder>(this, mViewModel.getTasks()) {
      @Override
      public TaskItemViewHolder onCreateViewHolder(MVVMObserver observer, ViewGroup parent) {
        return new TaskItemViewHolder(observer, parent);
      }
    };

    mBinding.list.setAdapter(mAdapter);
    mBinding.list.setLayoutManager(new LinearLayoutManager(getActivity()));
  }

  @Override
  public View onInflateView(LayoutInflater inflater, @Nullable ViewGroup container, @Nullable Bundle savedInstanceState) {
    mBinding = DataBindingUtil.inflate(inflater, R.layout.tasks_fragment, container, false);
    return mBinding.getRoot();
  }

  @Override
  public void onInitializeViewModels() {
    mViewModel = new TasksViewModel();
    addViewModel(mViewModel);
  }
}
```

```java
public class TaskItemViewHolder extends RecyclerViewBindingViewHolder<Task> {

  private final TaskItemViewHolderBinding mBinding;

  private TaskItemViewModel mViewModel;

  public TaskItemViewHolder(MVVMObserver observer, ViewGroup parent) {
    super(observer, parent, R.layout.task_item_view_holder);

    mBinding = DataBindingUtil.bind(itemView);
    mBinding.setViewModel(mViewModel);
  }

  @Override
  public void bind(Task data) {
    mViewModel.setTask(data);
    mBinding.executePendingBindings();
  }

  @Override
  public void onInitializeViewModels() {
    mViewModel = new TaskItemViewModel();
    addViewModel(mViewModel);
  }
}
```