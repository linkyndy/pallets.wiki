```ruby
class ServeDinner < Pallets::Workflow
  # Not all tasks have dependencies
  task GiveMenu

  # Dependencies can be defined using the hash rocket: AskForOrder depends on
  # GiveMenu
  task AskForOrder => GiveMenu

  # ...or more explicitly, using depends_on
  task BringFood, depends_on: AskForOrder

  # A task can depend on multiple other tasks
  task AskForAnythingElse => [AskForOrder, BringFood]
end
```