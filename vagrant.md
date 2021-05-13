[doc](https://www.vagrantup.com/docs/index.html)

## plugin

* [dotenv](https://github.com/bkeepers/dotenv)
* [vagrant-vbguest](https://github.com/dotless-de/vagrant-vbguest)
* [vagrant-share](https://www.vagrantup.com/docs/share)

### install plugin

```ruby
def install_plugin(plugin)
  system "vagrant plugin install #{plugin}" unless Vagrant.has_plugin? plugin
end

install_plugin('dotenv')
```

## synced_folder

```ruby
  if RUBY_PLATFORM =~ /darwin/
    config.vm.synced_folder ".", "/path/to/target", type: "nfs", :mount_options => ["noatime", "vers=3", "udp", "nolock"]
  else
    config.vm.synced_folder ".", "/path/to/target"
  end
```