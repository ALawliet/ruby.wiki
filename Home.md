Mac M1 Monterey
```
rvm install 3.2.0 => Error running '__rvm_make -j8' 
```
I solved the problem like this
```
brew install openssl@3

rvm remove 3.3.0;
rvm cleanup all;
rvm reinstall 3.3.0 --with-openssl-dir=$(brew --prefix openssl) --with-readline-dir=$(brew --prefix readline) --with-libyaml-dir=$(brew --prefix libyaml)  --disable-dtrace --disable-docs;
```