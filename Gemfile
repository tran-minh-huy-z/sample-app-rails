source "https://rubygems.org"
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

# Ruby on Rails
gem "rails", "~> 7.1.3" # Giữ nguyên version này
gem "puma", "~> 6.0"   # Nâng cấp lên version 6.x trở lên cho Rails 7
gem "jbuilder", "~> 2.11"
gem "bootsnap", ">= 1.16.0", require: false # Nâng cấp để tương thích tốt hơn

# Frontend & Asset Pipeline (Cập nhật tiêu chuẩn của Rails 7)
# Rails 7.1 sử dụng Bun/esbuild/Webpack thông qua jsbundling-rails
# và Tailwind/Sass/Bootstrap thông qua cssbundling-rails.

# Nếu bạn muốn sử dụng Sass, hãy dùng gem 'sassc-rails' thay vì 'sass-rails'
# hoặc sử dụng gem 'cssbundling-rails' và 'sass'
# gem "sassc-rails"

# Rails 7.1 không dùng Turbolinks nữa, mà dùng Turbo (từ Hotwire)
# gem "turbo-rails" # (Nếu bạn tạo app Rails 7 mới, nó sẽ có sẵn gem này)


group :development, :test do
  gem "sqlite3", "~> 1.6" # Giữ phiên bản mới nhất (1.6.x)
  # byebug không còn được dùng phổ biến trong Rails 7
  # thay thế bằng 'debug' (mặc định của Rails 7) hoặc 'pry-rails'
  gem "debug", platforms: %i[mri] 
end

group :development do
  gem "web-console", "~> 4.2" 
  # listen, spring, spring-watcher-listen đã được loại bỏ hoặc tích hợp khác trong Rails 7.1
  # Thường chỉ cần 'web-console' và 'debug' là đủ
end

group :test do
  # Các gem test này vẫn hoạt động tốt, nhưng có thể cập nhật lên phiên bản mới hơn.
  gem "capybara", "~> 3.39"
  gem "selenium-webdriver", "~> 4.0"
  gem "webdrivers" # Bỏ giới hạn version, nên để Bundler tự tìm version tương thích
  gem "rails-controller-testing" # Giữ nguyên
  gem "minitest", "~> 5.20"
  gem "minitest-reporters", "~> 1.6"
  gem "guard", "~> 2.18"
  gem "guard-minitest", "~> 2.4.6"
end

gem "tzinfo-data", platforms: [ :mingw, :mswin, :x64_mingw, :jruby ]