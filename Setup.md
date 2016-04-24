## Activity

```java
public class TaskDetailActivity extends MVVMActivity {

  private TaskDetailActivityBinding mBinding;

  private TaskDetailViewModel mViewModel;

  @Override
  public void onInitializeViewModels() {
    mViewModel = new TaskDetailViewModel(taskId);
    addViewModel(mViewModel);
  }

  @Override
  public void onSetContentView(Bundle savedInstanceState) {
    mBinding = DataBindingUtil.setContentView(this, R.layout.task_detail_activity);
    mBinding.setViewModel(mViewModel);

    setSupportActionBar(mBinding.toolbar);
    getSupportActionBar().setDisplayHomeAsUpEnabled(true);
    mBinding.toolbar.setNavigationOnClickListener(v -> onBackPressed());
  }
}
```
