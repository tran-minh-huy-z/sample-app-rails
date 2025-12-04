source "https://rubygems.org"
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

gem "rails", "~> 7.1.3"
gem "puma", "~> 5.0"
gem "sass-rails", "~> 6.0"
gem "webpacker", "~> 4.3"
gem "turbolinks", "~> 5.2"
gem "jbuilder", "~> 2.11"
gem "bootsnap", ">= 1.7.0", require: false

group :development, :test do
  gem "sqlite3", "~> 1.6"
  gem "byebug", "~> 11.1", platforms: [ :mri, :mingw, :x64_mingw ]
end

group :development do
  gem "web-console", "~> 4.2"
  gem "listen", "~> 3.7"
  gem "spring", "~> 4.0"
  gem "spring-watcher-listen", "~> 2.0"
end

group :test do
  gem "capybara", "~> 3.35"
  gem "selenium-webdriver", "~> 4.0"
  gem "webdrivers", "~> 5.0"
  gem "rails-controller-testing", "~> 1.0"
  gem "minitest", "~> 5.14"
  gem "minitest-reporters", "~> 1.4"
  gem "guard", "~> 2.16"
  gem "guard-minitest", "~> 2.4.6"
end

gem "tzinfo-data", platforms: [ :mingw, :mswin, :x64_mingw, :jruby ]
