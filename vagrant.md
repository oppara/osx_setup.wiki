[doc](https://www.vagrantup.com/docs/index.html)

## plugin

* [dotenv](https://github.com/bkeepers/dotenv)
* [vagrant-cachier](https://github.com/fgrehm/vagrant-cachier)
* [vagrant-vbguest](https://github.com/dotless-de/vagrant-vbguest)


windows only
* [vagrant-winnfsd](https://github.com/winnfsd/vagrant-winnfsd)

```ruby
def install_plugin(plugin)
  system "vagrant plugin install #{plugin}" unless Vagrant.has_plugin? plugin
end

install_plugin('dotenv')
```