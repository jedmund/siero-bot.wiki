### Siero can help you suppress your gambling addiction.

You can always access help in Discord with `$gacha help`.

### Shorthand
This guide uses `$gacha`, but Siero will also listen if you use `$g`.

### Commands
Siero provides a variety of ways to help with your gambling addiction.

A single Premium Gala draw
```ruby
$gacha yolo
```

A 10-part Premium Gala draw
```ruby
$gacha ten
```

A spark (30 10-part Premium Gala draws)
```ruby
$gacha spark
```

Pull until you get a target item
```ruby
$gacha until <item>

# Example
$gacha until Belial
```

### Galas and Seasons
When using Siero's gacha commands, you can add a **gala** and/or a **season**.

**Galas** will affect the gacha pool as well as the draw rate.
```ruby
# The default gala is "premium", which is a 3% draw rate with the base gacha pool.
# These two commands do the same thing:
$gacha ten
$gacha ten premium

# "flash" and "legend" increase the draw rate to 6% and adds their respective characters to the gacha pool.
$gacha spark flash
$gacha spark legend

# You can also use shorthand for "flash" and "legend" respectively.
$g yolo ff
$g yolo lf
```

**Seasons** only affect the gacha pool. The available seasons are `valentine`, `summer`, `halloween`, and `holiday`.
```ruby
# You have to specify a gala if you want to also add a season
# This will NOT work:
$gacha ten summer

# But this will work!
$gacha ten premium summer

# Of course, you can also combine seasons with the rate-up galas:
# Fun fact: These combinations never happen in the real game!
$gacha spark flash halloween
$gacha spark legend holiday
```

### Rate-ups
You can set rate-ups for the gacha rolls that you perform to more accurately simulate Granblue Fantasy's gacha system.

**Rate-ups only affect your rolls.** Other members of your server will need to set their own rate-ups or copy yours.

The rate-up system will only evaluate the units that appear in the gala or season applied when a roll command is used. For example, if you have a rate-up for Sturm (Flash Gala) and Reinhardtzar (Legend Gala), and use `$gacha spark flash`, Reinhardtzar will not appear and his rate will not be calculated when determining final item rates.

Checking your rate-up
```ruby
$gacha rateup check
```

Setting your rate-up
```ruby
$gacha rateup set <item> <rate>, [...]

# Example
$gacha rateup set Pholia (Grand) 0.3
$gacha rateup set Pholia (Grand) 0.3, Cain (Grand) 0.3
```

Clearing your rate-up
```ruby
$gacha rateup clear
$gacha rateup reset
```

Copying another member's rate-up 
Note: You must mention the user you're copying from
```ruby
$gacha rateup copy <@user>

# Example
$gacha rateup copy @jedmund
```