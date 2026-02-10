source 'https://rubygems.org'

ruby '3.2.0'

# Bundle edge Rails instead: gem 'rails', github: 'rails/rails'
gem 'rails', '~> 7.1.0'

gem 'rails_12factor'
gem 'puma', '~> 6.4'

# Use sqlite3 as the database for Active Record
group :development, :test do
	gem 'sqlite3', '~> 1.6'
end

group :production do
	gem 'pg', '~> 1.5'
end

# Using devise
gem 'devise', '~> 4.9'

# Using simple form
gem 'simple_form', '~> 5.3'
gem 'country_select', '~> 8.0'

# Use SCSS for stylesheets
gem 'sassc-rails', '~> 2.1.0'

# Use Uglifier as compressor for JavaScript assets
gem 'uglifier', '~> 4.2'

# Use CoffeeScript for .js.coffee assets and views
gem 'coffeescript', '~> 2.7.0'

# See https://github.com/sstephenson/execjs#readme for more supported runtimes
# gem 'therubyracer', platforms: :ruby

# Use jquery as the JavaScript library
gem 'jquery-rails', '~> 4.6'

# Turbolinks makes following links in your web application faster. Read more: https://github.com/rails/turbolinks
gem 'turbolinks', '~> 5.2'

# Build JSON APIs with ease. Read more: https://github.com/rails/jbuilder
gem 'jbuilder', '~> 2.11'

group :doc do
  # bundle exec rake doc:rails generates the API under doc/api.
  gem 'sdoc', '~> 2.6', require: false
end

group :development do
  gem 'web-console', '~> 4.2'
  gem 'listen', '~> 3.8'
end

# Use ActiveModel has_secure_password
# gem 'bcrypt-ruby', '~> 3.0.0'

# Use unicorn as the app server
# gem 'unicorn'

# Use Capistrano for deployment
# gem 'capistrano', group: :development

# Use debugger
#gem 'debugger', group: [:development, :test]
