Welcome to the capistrano-sidekiq
---

### Install with Rails

Add `capistrano-sidekiq` to your Gemfile

``` ruby
gem 'capistrano-sidekiq' , group: :development
```

Run `cap -T sidekiq` in the terminal to get a full list of the sidekiq commands:

``` bash
cap sidekiq:quiet                  # Quiet sidekiq (stop processing new tasks)
cap sidekiq:respawn                # Respawn missing sidekiq proccesses
cap sidekiq:restart                # Restart sidekiq
cap sidekiq:rolling_restart        # Rolling-restart sidekiq
cap sidekiq:start                  # Start sidekiq
cap sidekiq:stop                   # Stop sidekiq
```

### Config with `capistrano-sidekiq`
Before running sidekiq in your server, you can configure the behaviour of your Sidekiq instances through `capistrano-sidekiq`.

Sidekiq allows quite a wide range of command parameters at boot time. For example: 

``` bash
bundle exec sidekiq 
    --index 0 
    --pidfile /tmp/pids/sidekiq.pid 
    --environment production 
    --logfile /var/log/sidekiq.log 
    --queue notification 
    --concurrency 10 
    --daemon
```

Sidekiq also supports configuration files:
``` ruby
:concurrency: 5
:pidfile: /tmp/pids/sidekiq.pid

:queues:
    - default
    - [another_queue, 2]

development:
  :concurrency: 5
staging:
  :concurrency: 10
production:
  :concurrency: 20
```

All these settings can be forwarded to Sidekiq from `capistrano-sidekiq`, setting them in Capistrano stage files. Here the default values:

```ruby
:sidekiq_default_hooks =>  true
:sidekiq_pid =>  File.join(shared_path, 'tmp', 'pids', 'sidekiq.pid')
:sidekiq_env =>  fetch(:rack_env, fetch(:rails_env, fetch(:stage)))
:sidekiq_log =>  File.join(shared_path, 'log', 'sidekiq.log')
:sidekiq_options =>  nil
:sidekiq_require => nil
:sidekiq_tag => nil
:sidekiq_config => nil
:sidekiq_queue => nil
:sidekiq_timeout =>  10
:sidekiq_role =>  :app
:sidekiq_processes =>  1
:sidekiq_concurrency => nil
```

Values can alternatively be loaded from a Sidekiq configuration file.

``` ruby
## or use config.yml file
set :sidekiq_config, "#{current_path}/config/sidekiq.yml"
```

or (for Capistrano 3.x)

``` ruby
set :sidekiq_config, -> { File.join(shared_path, 'config', 'sidekiq.yml') }
```

##### sidekiq_default_hooks

`capistrano-sidekiq` adds some default hooks when `capistrano-rails` is installed.
```
task :add_default_hooks do
  after 'deploy:starting', 'sidekiq:quiet'
  after 'deploy:updated', 'sidekiq:stop'
  after 'deploy:reverted', 'sidekiq:stop'
  after 'deploy:published', 'sidekiq:start'
end
```

Sidekiq will start or stop automatically during Rails deployments. Just set `sidekiq_default_hooks` to `false` if you don't want this to happen.

### Start manually

Try:
```
$ cap production sidekiq:start
```


### Other 

Remember to set `pty` to `false` in Capistrano 3.x to start Sidekiq. A [Github issue](https://github.com/seuros/capistrano-sidekiq/issues/23) about it is currently opened.
