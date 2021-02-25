# Gollum+GitHub搭建个人Wiki
---
## 配置

1.新建一个GitHub Repository 命名为 xxx.github.io (不确定能否用其它命名方式，个人觉得应该可以)

2.打开已创建Repository的Setting页面勾选Features 栏目中的这两个选项 **Wikis**和**Restrict editing to collaborators only**(这两个选项默认是开启的该步骤可以跳过)

![Features栏目选项](images/setting_features.png)

3.进入GitHub该Repository中的Wiki栏目，复制该栏目下**Clone this wiki locally**中的内容，把Wiki clone 到本地并进入该目录

4.终端执行`gem install gollum`一下是我按照gollum过程中遇到的错误

```
1> gem install gollum
报错
Fetching: rugged-0.99.0.gem (100%)
Building native extensions. This could take a while...
ERROR:  Error installing gollum:
	ERROR: Failed to build gem native extension.

    current directory: /Users/blackchena/.rvm/gems/ruby-2.5.1/gems/rugged-0.99.0/ext/rugged
/Users/blackchena/.rvm/rubies/ruby-2.5.1/bin/ruby -r ./siteconf20210225-19841-8zdyv5.rb extconf.rb
checking for gmake... no
checking for make... yes
checking for cmake... no
ERROR: CMake is required to build Rugged.
*** extconf.rb failed ***
Could not create Makefile due to some reason, probably lack of necessary
libraries and/or headers.  Check the mkmf.log file for more details.  You may
need configuration options.

Provided configuration options:
	--with-opt-dir
	--with-opt-include
	--without-opt-include=${opt-dir}/include
	--with-opt-lib
	--without-opt-lib=${opt-dir}/lib
	--with-make-prog
	--without-make-prog
	--srcdir=.
	--curdir
	--ruby=/Users/blackchena/.rvm/rubies/ruby-2.5.1/bin/$(RUBY_BASE_NAME)
	--with-sha1dc
	--without-sha1dc
	--use-system-libraries

To see why this extension failed to compile, please check the mkmf.log which can be found here:

  /Users/blackchena/.rvm/gems/ruby-2.5.1/extensions/x86_64-darwin-18/2.5.0/rugged-0.99.0/mkmf.log

extconf failed, exit code 1

Gem files will remain installed in /Users/blackchena/.rvm/gems/ruby-2.5.1/gems/rugged-0.99.0 for inspection.
Results logged to /Users/blackchena/.rvm/gems/ruby-2.5.1/extensions/x86_64-darwin-18/2.5.0/rugged-0.99.0/gem_make.out
black-2:blackchena.github.io.wiki blackchena$ sublime /Users/blackchena/.rvm/gems/ruby-2.5.1/extensions/x86_64-darwin-18/2.5.0/rugged-0.99.0/mkmf.log

2> brew install gmake
报错
Error: homebrew-core is a shallow clone. To `brew update` first run:
  git -C "/usr/local/Homebrew/Library/Taps/homebrew/homebrew-core" fetch --unshallow
This restriction has been made on GitHub's request because updating shallow
clones is an extremely expensive operation due to the tree layout and traffic of
Homebrew/homebrew-core. We don't do this for you automatically to avoid
repeatedly performing an expensive unshallow operation in CI systems (which
should instead be fixed to not use shallow clones). Sorry for the inconvenience!
==> Searching for similarly named formulae...
Error: No similarly named formulae found.
Error: No available formula or cask with the name "gmake".
==> Searching for a previously deleted formula (in the last month)...
Warning: homebrew/core is shallow clone. To get complete history run:
  git -C "$(brew --repo homebrew/core)" fetch --unshallow

Error: No previously deleted formula found.
==> Searching taps on GitHub...
Error: No formulae found in taps.

3>git -C "/usr/local/Homebrew/Library/Taps/homebrew/homebrew-core" fetch --unshallow
成功

4> brew install gmake
报错
==> Searching for similarly named formulae...
Error: No similarly named formulae found.
Error: No available formula or cask with the name "gmake".
==> Searching for a previously deleted formula (in the last month)...
Error: No previously deleted formula found.
==> Searching taps on GitHub...
Error: No formulae found in taps.

改为安装cmake
5> brew install cmake
成功
6> gem install gollum
成功

```

5.在wiki目录执行`gollum`命令

6.本地成功启动维基打开网址：http://0.0.0.0:4567/