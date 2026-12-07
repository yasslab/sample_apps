source 'https://rubygems.org'
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby '3.4.13'

gem 'bcrypt',          '3.1.22'
gem 'bootsnap',        '1.18.6', require: false
gem 'bootstrap-sass',  '3.4.1'
gem 'concurrent-ruby', '1.3.7'
gem 'importmap-rails', '1.1.5'
gem 'jbuilder',        '2.14.1'
gem 'puma',            '7.2.4'
gem 'rails',           '8.1.4.1'
gem 'sassc-rails',     '2.1.2'
gem 'sprockets-rails', '3.4.2'
gem 'sqlite3',         '2.10.2'
gem 'stimulus-rails',  '1.2.1'
gem 'turbo-rails',     '1.4.0'

group :development, :test do
  gem 'debug', '1.11.0', platforms: %i[mri mingw x64_mingw]
  gem 'reline', '0.5.10'
end

group :development do
  gem 'irb',                 '1.15.2'
  gem 'repl_type_completor', '0.1.10'
  gem 'solargraph',          '0.61.0'
  gem 'web-console',         '4.2.0'
end

group :test do
  gem 'capybara',                 '3.38.0'
  gem 'guard',                    '2.18.0'
  gem 'guard-minitest',           '2.4.6'
  gem 'minitest',                 '5.25.5'
  gem 'minitest-reporters',       '1.6.1'
  gem 'selenium-webdriver',       '4.54.0'
end

# Windows ではタイムゾーン情報用の tzinfo-data gem を含める必要があります
# gem "tzinfo-data", platforms: %i[ mingw mswin x64_mingw jruby ]
