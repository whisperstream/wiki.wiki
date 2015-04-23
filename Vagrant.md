https://blog.engineyard.com/2014/building-a-vagrant-box

To pass variables into vagrant file, use env variables:

i.e. SOMEVAR="abc" vagrant up

To save vagrant package with a specific name use following otherwise "package.box" is the default 

vagrant package --base ubuntu_utopic64 --output vagrant-ubuntu64.box

