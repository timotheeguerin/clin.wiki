Shell is a class to help interaction with the user such as asking him questions.

# Create a new shell

```ruby
# Simple creation
Clin::Shell.new

#  Use other input
Clin::Shell.new(input: my_stdin)

# Use other output
Clin::Shell.new(output: my_stdout)
```

# Available methods:


## #ask
This is the simplest interaction. It ask the user for a reply by printing the statement.
If the user reply nothing then the default value will be used.
```ruby
shell = Clin::Shell.new

# Simple ask
value = shell.ask('Where are you from?')
# $ Where are you from? France
value # => 'France'

# With default value
value = shell.ask('Where are you from?', default: 'France')
# $ Where are you from?
value # => 'France'

# Using autocomplete
shell.ask('Where are you from?', autocomplete: %w(usa france germany italy))

# Using autocomplete with proc
auto_proc = proc do |s| # s is the currently inputed content by the user(see Readline)
 s == 'f' ? 'France' : s # Will autocomplete france if tab when input is f
end
shell.ask('Where are you from?', autocomplete: auto_proc)

# Don't show user input
value = shell.ask('Where are you from?', echo: false)
# $ Where are you from?
value # => 'France'

# Don't add user input to history(if user reply is sensitive for example).
value = shell.ask('Where are you from?', add_to_history: false)
```
## choose(statement, choices, default: nil, allow_initials: false)
Choose will ask the user to make a choice in the given list of `choices`.
* `choices`: List of choices. This can be an array of choices or a Hash with the key being the choice and value the description.
* `default`: A default value can also be supplied in the case the user will return nothing.
* `allow_initals`: will allow the user to select the options using initals instead of the full choice(e.g. `y` instead of `yes`)

Choose will keep asking the user until he choose a valid answer. On every failed answer the help menu will be printed.

```ruby
choice = choose('Choose a country?', %w(usa france germany italy))
# $ Choose a country? [usa,france,germany,italy] france
choice # => "france"

choose('Choose a country?', %w(usa france germany italy, allow_initals: true))
# $ Choose a country? [ufgi] f
choice # => "france"

choose('Choose a country?', %w(usa france germany italy, default: 'germany', allow_initals: true))
# $ Choose a country? [ufGi]
choice # => "germany"
```

## yes_or_no(statement, default: nil, persit: false)
Ask a simple yes no question. Initals are allowed so the user can respond with yes, no, y and n.
2 helper methods are also provided `yes?` and `no?` which respectively set the default to `yes` and `no`.
* `default` must be `'yes'` or `'no'`
* `persit` This add a new choice `always` which will rembember for all follwing yes_or_no question having persit set to true and won't ask the user again.
```ruby
choice = yes_or_no('Is the earth round?')
# $ Is the earth round? [yn] y
choice # => "yes"

choice = yes?('Is the earth round?')
# $ Is the earth round? [Yn]
choice # => "yes"

choice = no?('Is the earth flat?')
# $ Is the earth flat? [yN]
choice # => "no"

# Persist example:
choice = yes?('Is the earth round?', persit: true)
# $ Is the earth round? [Yna] a
choice #=> "yes"

choice2 = yes?('Is the earth round?', persit: true)
# Doesn't prompt the user this time.
choice2 #=> "yes"
```

# file_conflict(filename, default: nil, &block)
Helper method to deal with file conflict. This will propose the user the following choices:
* yes: Yes for this one
* no: No for this one
* all: Yes for all one
* quit: Quit the program
* diff: Diff the 2 files
* help: Show the help

The `block` is used in case the user choose `:diff`. It should return the new content of the file.

2 helper methods are also provided `#overwrite?` and `keep?` that respectively default to `yes` and `no`