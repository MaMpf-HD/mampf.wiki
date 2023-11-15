MaMpf is written in Ruby on Rails. For the parts of the code written in Ruby, we have adopted Shopify's [Ruby Style Guide](https://ruby-style-guide.shopify.dev/). There are some notable exceptions:
* Lines are limited to 80 characters.
* We do not make use of the `# frozen_string_literal: true` magic comment on the top of files.
* We enforce using `def self.method_name` to define class methods, see [here](https://docs.rubocop.org/rubocop/cops_style.html#enforcedstyle-def_self-default).