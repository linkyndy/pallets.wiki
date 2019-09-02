Sometimes, the structure of workflows is dynamic and thus cannot be defined by subclassing `Pallets::Workflow`. For this, Pallets employs _anonymous_ workflows (think of anonymous functions), which are nameless workflows ("disposable", unbound to any constant) that can be defined during runtime:

```ruby
workflow = Pallets::Workflow.build do
  task 'Anonymous'
end
```

Running anonymous workflows is the same as running the regular ones:

```ruby
workflow.new.run
```