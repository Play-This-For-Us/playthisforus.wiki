# Contributing to the Project

## Before making a pull request
#### Style check
To check your Ruby style, use rubocop (`gem install rubocop`).

Just run it from the project directory: `rubocop`

We also use CoffeeLint for CoffeeScript, with the configuration file `coffeelint.json`.


These are just recommendations, and you don't have to have your code pass entirely.

#### Test cases
If you add features, please write [RSpec](http://rspec.info/) test cases. Even if you don't add anything new, run the tests to ensure that they work.

Run rspec: `foreman r rspec`

## Making the Pull Request
Once you make your changes, make a pull request on GitHub. Somewhere in the description, include a user story (as a [role], I want [thing], so that [end result]) that describes the change. Also include an estimate of how long it took to complete the change.

This pull request will be reviewed by at least one developer and then can be merged.