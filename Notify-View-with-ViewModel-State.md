State plays an important role in MVVMLifeCycle. It is used to notify some implicit events to the View. For example: showing dialog, progressbar, start new activity...

## SetState in ViewModel

```java
public class TasksViewModel extends MVVMViewModel<TasksViewModel.State> {

  @Inject
  protected TaskService mTaskService;

  private List<Task> mTasks = new ArrayList<>();

  public TasksViewModel() {
    Injector.component.inject(this);
  }

  @Override
  public void onCreate() {
    super.onCreate();

    manageSubscription(subscribe(TaskItemViewModel.Event.ON_TASK_ITEM_CLICK, new Event1<>(this::onTaskItemClick)),
        UnsubscribeLifeCycle.DESTROY);
    manageSubscription(subscribe(TaskItemViewModel.Event.ON_ACTIVE_TASK_ITEM_CLICK, new Event1<>(this::onActiveTaskItemClick)),
        UnsubscribeLifeCycle.DESTROY);
    manageSubscription(subscribe(TaskItemViewModel.Event.ON_COMPLETE_TASK_ITEM_CLICK, new Event1<>(this::onCompleteTaskItemClick)),
        UnsubscribeLifeCycle.DESTROY);

    manageSubscription(mTaskService.observeTaskCreate().compose(Transformer.applyComputationScheduler())
        .subscribe(this::onTaskCreate, Throwable::printStackTrace), UnsubscribeLifeCycle.DESTROY);

    manageSubscription(mTaskService.observeTaskUpdate().compose(Transformer.applyComputationScheduler())
        .subscribe(this::onTaskUpdate, Throwable::printStackTrace), UnsubscribeLifeCycle.DESTROY);

    manageSubscription(mTaskService.observeTaskRemove().compose(Transformer.applyComputationScheduler())
        .subscribe(this::onTaskRemove, Throwable::printStackTrace), UnsubscribeLifeCycle.DESTROY);

    reloadData(false);
  }

  public List<Task> getTasks() {
    return mTasks;
  }

  public void reloadData() {
    reloadData(false);
  }

  protected void onActiveTaskItemClick(Task task) {
    manageSubscription(mTaskService.active(task.getId())
        .compose(Transformer.applyComputationScheduler())
        .subscribe(aVoid -> setState(State.ACTIVE_TASK), Throwable::printStackTrace), UnsubscribeLifeCycle.DESTROY);
  }

  protected void onCompleteTaskItemClick(Task task) {
    manageSubscription(mTaskService.complete(task.getId())
        .compose(Transformer.applyComputationScheduler())
        .subscribe(aVoid -> setState(State.COMPLETE_TASK), Throwable::printStackTrace), UnsubscribeLifeCycle.DESTROY);
  }

  protected void onTaskCreate(Task task) {
    mTasks.add(task);
    setState(State.CREATED_TASK, Constants.Key.INDEX, mTasks.size() - 1);
  }

  protected void onTaskItemClick(Task task) {
    setState(State.CLICK_TASK, Constants.Key.ID, task.getId());
  }

  protected void onTaskRemove(Task task) {
    mTasks.remove(task);
    setState(State.REMOVED_TASK);
  }

  protected void onTaskUpdate(Task task) {
    Task tmp;
    int n = mTasks.size();
    for (int i = 0; i < n; i++) {
      tmp = mTasks.get(i);
      if (task.getId().equals(tmp.getId())) {
        tmp.setTitle(task.getTitle());
        tmp.setDescription(task.getDescription());
        tmp.setCompleted(task.isCompleted());
        setState(State.UPDATED_TASK, Constants.Key.INDEX, i);
        break;
      }
    }
  }

  protected void reloadData(boolean init) {
    manageSubscription(mTaskService.getAll()
        .compose(Transformer.applyComputationScheduler())
        .subscribe(tasks -> {
          mTasks.clear();
          mTasks.addAll(tasks);
          if (!init) {
            setState(State.RELOADED_TASKS);
          }
        }), UnsubscribeLifeCycle.DESTROY);
  }

  public enum State {
    ACTIVE_TASK,
    COMPLETE_TASK,

    CLICK_TASK,

    RELOADED_TASKS,

    CREATED_TASK,
    REMOVED_TASK,
    UPDATED_TASK
  }
}
```

## Subscribe to state change in View

```java
public class TasksFragment extends MVVMFragment {

  ...

  @Override
  public void onCreateView() {
    super.onCreateView();

    ...

    manageSubscription(mViewModel.getState().subscribe(state -> {
      switch (state.getName()) {
        case ACTIVE_TASK:
          Snackbar.make(mBinding.swipeRefreshLayout, R.string.task_marked_active, Snackbar.LENGTH_SHORT).show();
          break;
        case COMPLETE_TASK:
          Snackbar.make(mBinding.swipeRefreshLayout, R.string.task_marked_complete, Snackbar.LENGTH_SHORT).show();
          break;
        case CLICK_TASK:
          startActivity(TaskDetailActivity.newIntent(getContext(), (String) state.getData().get(Constants.Key.ID)));
          break;
        case RELOADED_TASKS:
          mAdapter.notifyDataSetChanged();
          mBinding.swipeRefreshLayout.setRefreshing(false);
          break;
        case CREATED_TASK:
          mAdapter.notifyItemInserted((int) state.getData().get(Constants.Key.INDEX));
          break;
        case UPDATED_TASK:
          mAdapter.notifyItemChanged((int) state.getData().get(Constants.Key.INDEX));
          break;
        case REMOVED_TASK:
          mAdapter.notifyDataSetChanged();
          break;
      }
    }), UnsubscribeLifeCycle.DESTROY_VIEW);
  }
  
  ...
}
```