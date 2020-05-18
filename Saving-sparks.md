### Siero can help you save your sparks.

You can always access help in Discord with `$spark help`.

### Shorthand
This guide uses `$spark`, but Siero will also listen if you use `$s`.

### Currency
When using Siero's spark commands to record your progress, you must specify a `currency`. The `currency` argument accepts both singular and pluralized nouns.
```ruby
$spark set 100 crystals
$spark add 1 ticket
$spark remove 2 tentickets
```

### Commands
Siero provides a variety of ways to interact with your spark.

See the current status of your spark
```ruby
$spark status
```

Set an amount of a single currency
```ruby
$spark set <amount> <currency>

# Example
$spark set 100 crystals
```

Add an amount of a single currency to your total
```ruby
# Both of these work!
$spark add <amount> <currency>
$spark save <amount> <currency>

# Example
$spark save 100 crystals
```

Remove an amount of a single currency from your total
```ruby
# Both of these work!
$spark remove <amount> <currency>
$spark spend <amount> <currency>

# Example
$spark spend 100 crystals
```

Quickly set amounts for all currencies
```ruby
$spark quicksave <crystals> <tickets> <tentickets>

# Example
$spark quicksave 45200 78 2
```

### Spark Target

Set a target for your spark
```ruby
$spark target set <item>

# Example
$spark target set Ixaba
$spark target set Sturm (Grand)

# Use the keyword "(Unreleased)" to set units 
# that haven't been released yet as your target
$spark target set Alliah (Unreleased)
```

Check your spark target
```ruby
$spark target
```

### Leaderboard

Show a leaderboard of the top savers in the past 14 days (Server-only)
```ruby
$spark leaderboard
```

Show a leaderboard of the lowest savers in the past 14 days (Server-only)
```ruby
$spark loserboard
```