source "https://rubygems.org"

gem "jekyll", "~> 4.4.1"

# Replaced by the remote-theme:minima supported by 'jekyll-remote-theme'
#gem "minima", git: "https://github.com/jekyll/minima"

group :jekyll_plugins do
  gem 'jekyll-feed', "~> 0.18"
  gem 'jekyll-sitemap', "~> 1.4"
  gem 'jekyll-seo-tag', "~> 2.9"
  # 0.6+ is required: 0.4.x caps jekyll-sass-converter at 3.0.0, which conflicts
  # with the sass-embedded based converter pulled in by Jekyll 4.4.
  gem 'jekyll-remote-theme', "~> 0.6"
  #gem 'jekyll-admin'
  gem 'jekyll-paginate', "~> 1.1"
  gem 'jekyll-spaceship', git: 'https://github.com/jeffreytse/jekyll-spaceship' #, ref: '935ce5'
  #gem 'jekyll-pandoc'
  gem 'jekyll-redirect-from', "~> 0.17"
  gem 'jekyll-toc', "~> 0.19"
end

# Windows and JRuby does not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", "~> 1.2"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1.1", :platforms => [:mingw, :x64_mingw, :mswin]

gem "webrick"

# Ruby 3.4 removed these from the default gem set; Jekyll needs them explicitly.
gem "csv"
gem "base64"
gem "bigdecimal"
# Still a default gem in 3.4, but leaves the default set in Ruby 4.0.
# jekyll-spaceship loads it, so depend on it explicitly to stay warning-free.
gem "ostruct"
