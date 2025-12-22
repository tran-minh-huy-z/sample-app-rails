source "https://rubygems.org"
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

gem "rails", "~> 7.1.3"
gem 'image_processing', '~> 1.2'
gem 'mini_magick', '~> 4.11'
gem 'active_storage_validations', '~> 0.9.5'
gem "bcrypt", "~> 3.1.13"
gem "faker", "~> 2.20"
gem 'will_paginate', '~> 3.3.0'
gem 'bootstrap-will_paginate', '~> 1.0.0'
gem 'bootstrap-sass', '~> 3.4.1'
gem "puma", "~> 6.0"
gem "jbuilder", "~> 2.11"
gem "bootsnap", ">= 1.16.0", require: false
gem "importmap-rails"
gem "turbo-rails"
gem 'slim-rails'
gem 'sprockets-rails'
gem 'stimulus-rails'
gem 'pry-rails', '~> 0.3.9'

group :development, :test do
  gem "sqlite3", "~> 1.6"
  gem "debug", platforms: %i[mri] 
end

group :development do
  gem "web-console", "~> 4.2"
end

group :test do
  gem "capybara", "~> 3.39"
  gem "selenium-webdriver", "~> 4.39"
  gem "webdrivers"
  gem "rails-controller-testing"
  gem "minitest", "~> 5.20"
  gem "minitest-reporters", "~> 1.6"
  gem "guard", "~> 2.18"
  gem "guard-minitest", "~> 2.4.6"
end

gem "tzinfo-data", platforms: [ :mingw, :mswin, :x64_mingw, :jruby ]
