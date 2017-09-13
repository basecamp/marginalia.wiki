This works since `Marginalia::Comment` has API for "job"
And it just use the class name of "job" in comment

```ruby
# Written like
# https://github.com/mperham/sidekiq/blob/5-0/lib/sidekiq/middleware/server/active_record.rb
class SidekiqMarginaliaIntegeration
  def call(worker, _msg, _queue)
    Marginalia::Comment.update_job!(worker)
    yield
  ensure
    Marginalia::Comment.clear_job!
  end
end


Sidekiq.configure_server do |config|
config.server_middleware do |chain|
    chain.add(::SidekiqMarginaliaIntegeration)
  end
end

```