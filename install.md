The Caravel CMS runs on a Virtual for easy deployment on development machines. The machines come pre-provisioned (which means everything is already ready to go).

#What you need
- VirtualBox
- Vagrant

#How to install
- get the project: `git clone https://github.com/fimdomeio/CaravelCms.git`
- start the vm: `vagrant up`
- populate the database: `vagrant ssh -c "seed"`

At this point the site should be up and running at http://localhost:8000 and at the vm ip at http://192.168.33.10.
It might be a good idea to add this machine to [hosts file](http://www.howtogeek.com/howto/27350/beginner-geek-how-to-edit-your-hosts-file/). You might also consider making vagrant [do that automatically for you](https://github.com/cogitatio/vagrant-hostsupdater)

#Next Steps
- update anything that needs updating: `vagrant ssh -c "update"` (it takes a while)

This runs the script that is used to provision the machine, so it's a good reference to understand how the machine was built and as a dependencies reference for deployments. You can look at the file at /vagrant/provision/bootstrap.sh

- go read the [Developing](developing) page