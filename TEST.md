```
ishertz@ishertz-VMware-Virtual-Platform:~/桌面/OneTeach/onetech$ npm install

> node-sass@4.7.2 install /home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass
> node scripts/install.js

Downloading binary from https://github.com/sass/node-sass/releases/download/v4.7.2/linux-x64-64_binding.node
Cannot download "https://github.com/sass/node-sass/releases/download/v4.7.2/linux-x64-64_binding.node": 

HTTP error 404 Not Found

Hint: If github.com is not accessible in your location
      try setting a proxy via HTTP_PROXY, e.g. 

      export HTTP_PROXY=http://example.com:1234

or configure npm proxy via

      npm config set proxy http://example.com:8080

> uglifyjs-webpack-plugin@0.4.6 postinstall /home/ishertz/桌面/OneTeach/onetech/node_modules/uglifyjs-webpack-plugin
> node lib/post_install.js


> node-sass@4.7.2 postinstall /home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass
> node scripts/build.js

Building: /usr/local/nodejs/node-v10.24.1-linux-x64/bin/node /home/ishertz/桌面/OneTeach/onetech/node_modules/node-gyp/bin/node-gyp.js rebuild --verbose --libsass_ext= --libsass_cflags= --libsass_ldflags= --libsass_library=
gyp info it worked if it ends with ok
gyp verb cli [ '/usr/local/nodejs/node-v10.24.1-linux-x64/bin/node',
gyp verb cli   '/home/ishertz/桌面/OneTeach/onetech/node_modules/node-gyp/bin/node-gyp.js',
gyp verb cli   'rebuild',
gyp verb cli   '--verbose',
gyp verb cli   '--libsass_ext=',
gyp verb cli   '--libsass_cflags=',
gyp verb cli   '--libsass_ldflags=',
gyp verb cli   '--libsass_library=' ]
gyp info using node-gyp@3.8.0
gyp info using node@10.24.1 | linux | x64
gyp verb command rebuild []
gyp verb command clean []
gyp verb clean removing "build" directory
gyp verb command configure []
gyp verb check python checking for Python executable "python2" in the PATH
gyp verb `which` failed Error: not found: python2
gyp verb `which` failed     at getNotFoundError (/home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:13:12)
gyp verb `which` failed     at F (/home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:68:19)
gyp verb `which` failed     at E (/home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:80:29)
gyp verb `which` failed     at /home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:89:16
gyp verb `which` failed     at /home/ishertz/桌面/OneTeach/onetech/node_modules/isexe/index.js:42:5
gyp verb `which` failed     at /home/ishertz/桌面/OneTeach/onetech/node_modules/isexe/mode.js:8:5
gyp verb `which` failed     at FSReqWrap.oncomplete (fs.js:153:21)
gyp verb `which` failed  python2 { Error: not found: python2
gyp verb `which` failed     at getNotFoundError (/home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:13:12)
gyp verb `which` failed     at F (/home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:68:19)
gyp verb `which` failed     at E (/home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:80:29)
gyp verb `which` failed     at /home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:89:16
gyp verb `which` failed     at /home/ishertz/桌面/OneTeach/onetech/node_modules/isexe/index.js:42:5
gyp verb `which` failed     at /home/ishertz/桌面/OneTeach/onetech/node_modules/isexe/mode.js:8:5
gyp verb `which` failed     at FSReqWrap.oncomplete (fs.js:153:21)
gyp verb `which` failed   stack:
gyp verb `which` failed    'Error: not found: python2\n    at getNotFoundError (/home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:13:12)\n    at F (/home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:68:19)\n    at E (/home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:80:29)\n    at /home/ishertz/桌面/OneTeach/onetech/node_modules/which/which.js:89:16\n    at /home/ishertz/桌面/OneTeach/onetech/node_modules/isexe/index.js:42:5\n    at /home/ishertz/桌面/OneTeach/onetech/node_modules/isexe/mode.js:8:5\n    at FSReqWrap.oncomplete (fs.js:153:21)',
gyp verb `which` failed   code: 'ENOENT' }
gyp verb check python checking for Python executable "python" in the PATH
gyp verb `which` succeeded python /usr/local/bin/python
gyp verb check python version `/usr/local/bin/python -c "import sys; print "2.7.1
gyp verb check python version .%s.%s" % sys.version_info[:3];"` returned: %j
gyp verb get node dir no --target version specified, falling back to host node version: 10.24.1
gyp verb command install [ '10.24.1' ]
gyp verb install input version string "10.24.1"
gyp verb install installing version: 10.24.1
gyp verb install --ensure was passed, so won't reinstall if already installed
gyp verb install version is already installed, need to check "installVersion"
gyp verb got "installVersion" 9
gyp verb needs "installVersion" 9
gyp verb install version is good
gyp verb get node dir target node version installed: 10.24.1
gyp verb build dir attempting to create "build" dir: /home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass/build
gyp verb build dir "build" dir needed to be created? /home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass/build
gyp verb build/config.gypi creating config file
gyp verb build/config.gypi writing out config file: /home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass/build/config.gypi
gyp verb config.gypi checking for gypi file: /home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass/config.gypi
gyp verb common.gypi checking for gypi file: /home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass/common.gypi
gyp verb gyp gyp format was not specified; forcing "make"
gyp info spawn /usr/local/bin/python
gyp info spawn args [ '/home/ishertz/桌面/OneTeach/onetech/node_modules/node-gyp/gyp/gyp_main.py',
gyp info spawn args   'binding.gyp',
gyp info spawn args   '-f',
gyp info spawn args   'make',
gyp info spawn args   '-I',
gyp info spawn args   '/home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass/build/config.gypi',
gyp info spawn args   '-I',
gyp info spawn args   '/home/ishertz/桌面/OneTeach/onetech/node_modules/node-gyp/addon.gypi',
gyp info spawn args   '-I',
gyp info spawn args   '/home/ishertz/.node-gyp/10.24.1/include/node/common.gypi',
gyp info spawn args   '-Dlibrary=shared_library',
gyp info spawn args   '-Dvisibility=default',
gyp info spawn args   '-Dnode_root_dir=/home/ishertz/.node-gyp/10.24.1',
gyp info spawn args   '-Dnode_gyp_dir=/home/ishertz/桌面/OneTeach/onetech/node_modules/node-gyp',
gyp info spawn args   '-Dnode_lib_file=/home/ishertz/.node-gyp/10.24.1/<(target_arch)/node.lib',
gyp info spawn args   '-Dmodule_root_dir=/home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass',
gyp info spawn args   '-Dnode_engine=v8',
gyp info spawn args   '--depth=.',
gyp info spawn args   '--no-parallel',
gyp info spawn args   '--generator-output',
gyp info spawn args   'build',
gyp info spawn args   '-Goutput_dir=.' ]
gyp verb command build []
gyp verb build type Release
gyp verb architecture x64
gyp verb node dev dir /home/ishertz/.node-gyp/10.24.1
gyp verb `which` succeeded for `make` /usr/bin/make
gyp info spawn make
gyp info spawn args [ 'V=1', 'BUILDTYPE=Release', '-C', 'build' ]
make: 进入目录“/home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass/build”
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/ast.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/ast.o ../src/libsass/src/ast.cpp
In file included from ../src/libsass/src/ast.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/ast_fwd_decl.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/ast_fwd_decl.o ../src/libsass/src/ast_fwd_decl.cpp
In file included from ../src/libsass/src/ast_fwd_decl.cpp:1:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/base64vlq.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/base64vlq.o ../src/libsass/src/base64vlq.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/bind.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/bind.o ../src/libsass/src/bind.cpp
In file included from ../src/libsass/src/bind.cpp:3:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  cc '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer  -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/cencode.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/cencode.o ../src/libsass/src/cencode.c
../src/libsass/src/cencode.c: In function ‘base64_encode_block’:
../src/libsass/src/cencode.c:48:32: warning: this statement may fall through [-Wimplicit-fallthrough=]
   48 |                         result = (fragment & 0x003) << 4;
      |                         ~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~
../src/libsass/src/cencode.c:49:9: note: here
   49 |         case step_B:
      |         ^~~~
../src/libsass/src/cencode.c:59:32: warning: this statement may fall through [-Wimplicit-fallthrough=]
   59 |                         result = (fragment & 0x00f) << 2;
      |                         ~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~
../src/libsass/src/cencode.c:60:9: note: here
   60 |         case step_C:
      |         ^~~~
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/check_nesting.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/check_nesting.o ../src/libsass/src/check_nesting.cpp
In file included from ../src/libsass/src/check_nesting.hpp:4,
                 from ../src/libsass/src/check_nesting.cpp:4:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/color_maps.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/color_maps.o ../src/libsass/src/color_maps.cpp
In file included from ../src/libsass/src/color_maps.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/constants.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/constants.o ../src/libsass/src/constants.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/context.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/context.o ../src/libsass/src/context.cpp
In file included from ../src/libsass/src/context.cpp:9:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/cssize.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/cssize.o ../src/libsass/src/cssize.cpp
In file included from ../src/libsass/src/cssize.hpp:4,
                 from ../src/libsass/src/cssize.cpp:6:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/emitter.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/emitter.o ../src/libsass/src/emitter.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/environment.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/environment.o ../src/libsass/src/environment.cpp
In file included from ../src/libsass/src/environment.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/error_handling.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/error_handling.o ../src/libsass/src/error_handling.cpp
In file included from ../src/libsass/src/error_handling.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/eval.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/eval.o ../src/libsass/src/eval.cpp
In file included from ../src/libsass/src/eval.hpp:4,
                 from ../src/libsass/src/eval.cpp:10:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/expand.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/expand.o ../src/libsass/src/expand.cpp
In file included from ../src/libsass/src/expand.cpp:5:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/extend.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/extend.o ../src/libsass/src/extend.cpp
In file included from ../src/libsass/src/extend.hpp:7,
                 from ../src/libsass/src/extend.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/file.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/file.o ../src/libsass/src/file.cpp
In file included from ../src/libsass/src/listize.hpp:7,
                 from ../src/libsass/src/functions.hpp:4,
                 from ../src/libsass/src/sass_functions.hpp:6,
                 from ../src/libsass/src/file.cpp:23:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/functions.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/functions.o ../src/libsass/src/functions.cpp
In file included from ../src/libsass/src/listize.hpp:7,
                 from ../src/libsass/src/functions.hpp:4,
                 from ../src/libsass/src/functions.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
../src/libsass/src/functions.cpp: In function ‘void Sass::Functions::handle_utf8_error(const Sass::ParserState&, Sass::Backtrace*)’:
../src/libsass/src/functions.cpp:92:20: warning: catching polymorphic type ‘class utf8::invalid_code_point’ by value [-Wcatch-value=]
   92 |       catch (utf8::invalid_code_point) {
      |                    ^~~~~~~~~~~~~~~~~~
../src/libsass/src/functions.cpp:96:20: warning: catching polymorphic type ‘class utf8::not_enough_room’ by value [-Wcatch-value=]
   96 |       catch (utf8::not_enough_room) {
      |                    ^~~~~~~~~~~~~~~
../src/libsass/src/functions.cpp:100:20: warning: catching polymorphic type ‘class utf8::invalid_utf8’ by value [-Wcatch-value=]
  100 |       catch (utf8::invalid_utf8) {
      |                    ^~~~~~~~~~~~
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/inspect.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/inspect.o ../src/libsass/src/inspect.cpp
In file included from ../src/libsass/src/inspect.cpp:9:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/json.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/json.o ../src/libsass/src/json.cpp
../src/libsass/src/json.cpp: In function ‘char* json_encode_string(const char*)’:
../src/libsass/src/json.cpp:405:15: warning: catching polymorphic type ‘class std::exception’ by value [-Wcatch-value=]
  405 |   catch (std::exception) {
      |               ^~~~~~~~~
../src/libsass/src/json.cpp: In function ‘char* json_stringify(const JsonNode*, const char*)’:
../src/libsass/src/json.cpp:424:15: warning: catching polymorphic type ‘class std::exception’ by value [-Wcatch-value=]
  424 |   catch (std::exception) {
      |               ^~~~~~~~~
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/lexer.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/lexer.o ../src/libsass/src/lexer.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/listize.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/listize.o ../src/libsass/src/listize.cpp
In file included from ../src/libsass/src/listize.hpp:7,
                 from ../src/libsass/src/listize.cpp:6:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/memory/SharedPtr.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/memory/SharedPtr.o ../src/libsass/src/memory/SharedPtr.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/node.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/node.o ../src/libsass/src/node.cpp
In file included from ../src/libsass/src/node.hpp:7,
                 from ../src/libsass/src/node.cpp:4:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/output.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/output.o ../src/libsass/src/output.cpp
In file included from ../src/libsass/src/output.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/parser.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/parser.o ../src/libsass/src/parser.cpp
In file included from ../src/libsass/src/parser.hpp:7,
                 from ../src/libsass/src/parser.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/plugins.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/plugins.o ../src/libsass/src/plugins.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/position.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/position.o ../src/libsass/src/position.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/prelexer.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/prelexer.o ../src/libsass/src/prelexer.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/remove_placeholders.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/remove_placeholders.o ../src/libsass/src/remove_placeholders.cpp
In file included from ../src/libsass/src/remove_placeholders.hpp:6,
                 from ../src/libsass/src/remove_placeholders.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/sass.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/sass.o ../src/libsass/src/sass.cpp
In file included from ../src/libsass/src/listize.hpp:7,
                 from ../src/libsass/src/functions.hpp:4,
                 from ../src/libsass/src/sass_functions.hpp:6,
                 from ../src/libsass/src/sass.cpp:11:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/sass2scss.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/sass2scss.o ../src/libsass/src/sass2scss.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/sass_context.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/sass_context.o ../src/libsass/src/sass_context.cpp
In file included from ../src/libsass/src/sass_context.cpp:9:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/sass_functions.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/sass_functions.o ../src/libsass/src/sass_functions.cpp
In file included from ../src/libsass/src/values.hpp:4,
                 from ../src/libsass/src/sass_functions.cpp:5:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/sass_util.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/sass_util.o ../src/libsass/src/sass_util.cpp
In file included from ../src/libsass/src/node.hpp:7,
                 from ../src/libsass/src/sass_util.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/sass_values.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/sass_values.o ../src/libsass/src/sass_values.cpp
In file included from ../src/libsass/src/eval.hpp:4,
                 from ../src/libsass/src/sass_values.cpp:5:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/source_map.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/source_map.o ../src/libsass/src/source_map.cpp
In file included from ../src/libsass/src/source_map.cpp:7:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/subset_map.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/subset_map.o ../src/libsass/src/subset_map.cpp
In file included from ../src/libsass/src/subset_map.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/to_c.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/to_c.o ../src/libsass/src/to_c.cpp
In file included from ../src/libsass/src/to_c.cpp:3:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/to_value.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/to_value.o ../src/libsass/src/to_value.cpp
In file included from ../src/libsass/src/to_value.cpp:2:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/units.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/units.o ../src/libsass/src/units.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/utf8_string.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/utf8_string.o ../src/libsass/src/utf8_string.cpp
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/util.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/util.o ../src/libsass/src/util.cpp
In file included from ../src/libsass/src/util.cpp:3:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  g++ '-DNODE_GYP_MODULE_NAME=libsass' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DLIBSASS_VERSION="3.5.0.beta.2"' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -std=gnu++1y -std=c++0x -fexceptions -frtti -MMD -MF ./Release/.deps/Release/obj.target/libsass/src/libsass/src/values.o.d.raw   -c -o Release/obj.target/libsass/src/libsass/src/values.o ../src/libsass/src/values.cpp
In file included from ../src/libsass/src/values.hpp:4,
                 from ../src/libsass/src/values.cpp:3:
../src/libsass/src/ast.hpp: In member function ‘virtual size_t Sass::Number::hash()’:
../src/libsass/src/ast.hpp:1627:25: warning: loop variable ‘numerator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
../src/libsass/src/ast.hpp:1627:25: note: use reference type to prevent copying
 1627 |         for (const auto numerator : numerator_units())
      |                         ^~~~~~~~~
      |                         &
../src/libsass/src/ast.hpp:1629:25: warning: loop variable ‘denominator’ creates a copy from type ‘const std::__cxx11::basic_string<char>’ [-Wrange-loop-construct]
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
../src/libsass/src/ast.hpp:1629:25: note: use reference type to prevent copying
 1629 |         for (const auto denominator : denominator_units())
      |                         ^~~~~~~~~~~
      |                         &
  rm -f Release/obj.target/src/sass.a && ar crs Release/obj.target/src/sass.a Release/obj.target/libsass/src/libsass/src/ast.o Release/obj.target/libsass/src/libsass/src/ast_fwd_decl.o Release/obj.target/libsass/src/libsass/src/base64vlq.o Release/obj.target/libsass/src/libsass/src/bind.o Release/obj.target/libsass/src/libsass/src/cencode.o Release/obj.target/libsass/src/libsass/src/check_nesting.o Release/obj.target/libsass/src/libsass/src/color_maps.o Release/obj.target/libsass/src/libsass/src/constants.o Release/obj.target/libsass/src/libsass/src/context.o Release/obj.target/libsass/src/libsass/src/cssize.o Release/obj.target/libsass/src/libsass/src/emitter.o Release/obj.target/libsass/src/libsass/src/environment.o Release/obj.target/libsass/src/libsass/src/error_handling.o Release/obj.target/libsass/src/libsass/src/eval.o Release/obj.target/libsass/src/libsass/src/expand.o Release/obj.target/libsass/src/libsass/src/extend.o Release/obj.target/libsass/src/libsass/src/file.o Release/obj.target/libsass/src/libsass/src/functions.o Release/obj.target/libsass/src/libsass/src/inspect.o Release/obj.target/libsass/src/libsass/src/json.o Release/obj.target/libsass/src/libsass/src/lexer.o Release/obj.target/libsass/src/libsass/src/listize.o Release/obj.target/libsass/src/libsass/src/memory/SharedPtr.o Release/obj.target/libsass/src/libsass/src/node.o Release/obj.target/libsass/src/libsass/src/output.o Release/obj.target/libsass/src/libsass/src/parser.o Release/obj.target/libsass/src/libsass/src/plugins.o Release/obj.target/libsass/src/libsass/src/position.o Release/obj.target/libsass/src/libsass/src/prelexer.o Release/obj.target/libsass/src/libsass/src/remove_placeholders.o Release/obj.target/libsass/src/libsass/src/sass.o Release/obj.target/libsass/src/libsass/src/sass2scss.o Release/obj.target/libsass/src/libsass/src/sass_context.o Release/obj.target/libsass/src/libsass/src/sass_functions.o Release/obj.target/libsass/src/libsass/src/sass_util.o Release/obj.target/libsass/src/libsass/src/sass_values.o Release/obj.target/libsass/src/libsass/src/source_map.o Release/obj.target/libsass/src/libsass/src/subset_map.o Release/obj.target/libsass/src/libsass/src/to_c.o Release/obj.target/libsass/src/libsass/src/to_value.o Release/obj.target/libsass/src/libsass/src/units.o Release/obj.target/libsass/src/libsass/src/utf8_string.o Release/obj.target/libsass/src/libsass/src/util.o Release/obj.target/libsass/src/libsass/src/values.o
  rm -rf "Release/sass.a" && cp -af "Release/obj.target/src/sass.a" "Release/sass.a"
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/binding.o.d.raw   -c -o Release/obj.target/binding/src/binding.o ../src/binding.cpp
In file included from ../src/binding.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../src/binding.cpp: In function ‘void MakeCallback(uv_work_t*)’:
../src/binding.cpp:248:34: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  248 |     ctx_w->success_callback->Call(0, 0);
      |     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/binding.cpp:256:32: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  256 |     ctx_w->error_callback->Call(1, argv);
      |     ~~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/binding.cpp: In function ‘Nan::NAN_METHOD_RETURN_TYPE render(Nan::NAN_METHOD_ARGS_TYPE)’:
../src/binding.cpp:274:80: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
  274 | _queue_work(uv_default_loop(), &ctx_w->request, compile_it, (uv_after_work_cb)MakeCallback);
      |                                                             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

../src/binding.cpp: In function ‘Nan::NAN_METHOD_RETURN_TYPE render_file(Nan::NAN_METHOD_ARGS_TYPE)’:
../src/binding.cpp:308:80: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
  308 | _queue_work(uv_default_loop(), &ctx_w->request, compile_it, (uv_after_work_cb)MakeCallback);
      |                                                             ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

../src/binding.cpp: At global scope:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:573:7: warning: cast between incompatible function types from ‘void (*)(Nan::ADDON_REGISTER_FUNCTION_ARGS_TYPE)’ {aka ‘void (*)(v8::Local<v8::Object>)’} to ‘node::addon_register_func’ {aka ‘void (*)(v8::Local<v8::Object>, v8::Local<v8::Value>, void*)’} [-Wcast-function-type]
  573 |       (node::addon_register_func) (regfunc),                          \
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:607:3: note: in expansion of macro ‘NODE_MODULE_X’
  607 |   NODE_MODULE_X(modname, regfunc, NULL, 0)  // NOLINT (readability/null_usage)
      |   ^~~~~~~~~~~~~
../src/binding.cpp:346:1: note: in expansion of macro ‘NODE_MODULE’
  346 | NODE_MODULE(binding, RegisterModule);
      | ^~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
In file included from ../src/custom_function_bridge.h:7,
                 from ../src/sass_context_wrapper.h:9,
                 from ../src/binding.cpp:3:
../src/callback_bridge.h: In instantiation of ‘T CallbackBridge<T, L>::operator()(std::vector<void*>) [with T = Sass_Import**; L = void*]’:
../src/binding.cpp:19:16:   required from here
../src/callback_bridge.h:110:27: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  110 |       this->callback->Call(argv_v8.size(), &argv_v8[0])
      |       ~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h:110:27: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  110 |       this->callback->Call(argv_v8.size(), &argv_v8[0])
      |       ~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h: In instantiation of ‘T CallbackBridge<T, L>::operator()(std::vector<void*>) [with T = Sass_Value*; L = void*]’:
../src/binding.cpp:32:16:   required from here
../src/callback_bridge.h:110:27: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  110 |       this->callback->Call(argv_v8.size(), &argv_v8[0])
      |       ~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h:110:27: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  110 |       this->callback->Call(argv_v8.size(), &argv_v8[0])
      |       ~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h: In instantiation of ‘static void CallbackBridge<T, L>::dispatched_async_uv_callback(uv_async_t*) [with T = Sass_Value*; L = void*; uv_async_t = uv_async_s]’:
../src/callback_bridge.h:68:51:   required from ‘CallbackBridge<T, L>::CallbackBridge(v8::Local<v8::Function>, bool) [with T = Sass_Value*; L = void*]’
../src/custom_function_bridge.h:11:109:   required from here
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h: In instantiation of ‘static void CallbackBridge<T, L>::dispatched_async_uv_callback(uv_async_t*) [with T = Sass_Import**; L = void*; uv_async_t = uv_async_s]’:
../src/callback_bridge.h:68:51:   required from ‘CallbackBridge<T, L>::CallbackBridge(v8::Local<v8::Function>, bool) [with T = Sass_Import**; L = void*]’
../src/custom_importer_bridge.h:13:112:   required from here
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/create_string.o.d.raw   -c -o Release/obj.target/binding/src/create_string.o ../src/create_string.cpp
In file included from ../src/create_string.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../src/create_string.cpp: In function ‘char* create_string(Nan::MaybeLocal<v8::Value>)’:
../src/create_string.cpp:17:37: warning: ‘v8::String::Utf8Value::Utf8Value(v8::Local<v8::Value>)’ is deprecated: Use Isolate version [-Wdeprecated-declarations]
   17 |   v8::String::Utf8Value string(value);
      |                                     ^
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/v8.h:26,
                 from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:2892:28: note: declared here
 2892 |                   explicit Utf8Value(Local<v8::Value> obj));
      |                            ^~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8config.h:324:3: note: in definition of macro ‘V8_DEPRECATED’
  324 |   declarator __attribute__((deprecated(message)))
      |   ^~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/custom_function_bridge.o.d.raw   -c -o Release/obj.target/binding/src/custom_function_bridge.o ../src/custom_function_bridge.cpp
In file included from ../src/custom_function_bridge.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
In file included from ../src/custom_function_bridge.h:7,
                 from ../src/custom_function_bridge.cpp:3:
../src/callback_bridge.h: In instantiation of ‘static void CallbackBridge<T, L>::dispatched_async_uv_callback(uv_async_t*) [with T = Sass_Value*; L = void*; uv_async_t = uv_async_s]’:
../src/callback_bridge.h:68:51:   required from ‘CallbackBridge<T, L>::CallbackBridge(v8::Local<v8::Function>, bool) [with T = Sass_Value*; L = void*]’
../src/custom_function_bridge.h:11:109:   required from here
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/custom_importer_bridge.o.d.raw   -c -o Release/obj.target/binding/src/custom_importer_bridge.o ../src/custom_importer_bridge.cpp
In file included from ../src/custom_importer_bridge.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
In file included from ../src/custom_importer_bridge.h:7,
                 from ../src/custom_importer_bridge.cpp:3:
../src/callback_bridge.h: In instantiation of ‘static void CallbackBridge<T, L>::dispatched_async_uv_callback(uv_async_t*) [with T = Sass_Import**; L = void*; uv_async_t = uv_async_s]’:
../src/callback_bridge.h:68:51:   required from ‘CallbackBridge<T, L>::CallbackBridge(v8::Local<v8::Function>, bool) [with T = Sass_Import**; L = void*]’
../src/custom_importer_bridge.h:13:112:   required from here
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/sass_context_wrapper.o.d.raw   -c -o Release/obj.target/binding/src/sass_context_wrapper.o ../src/sass_context_wrapper.cpp
In file included from ../src/sass_context_wrapper.h:6,
                 from ../src/sass_context_wrapper.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
In file included from ../src/custom_function_bridge.h:7,
                 from ../src/sass_context_wrapper.h:9:
../src/callback_bridge.h: In instantiation of ‘static void CallbackBridge<T, L>::dispatched_async_uv_callback(uv_async_t*) [with T = Sass_Value*; L = void*; uv_async_t = uv_async_s]’:
../src/callback_bridge.h:68:51:   required from ‘CallbackBridge<T, L>::CallbackBridge(v8::Local<v8::Function>, bool) [with T = Sass_Value*; L = void*]’
../src/custom_function_bridge.h:11:109:   required from here
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h: In instantiation of ‘static void CallbackBridge<T, L>::dispatched_async_uv_callback(uv_async_t*) [with T = Sass_Import**; L = void*; uv_async_t = uv_async_s]’:
../src/callback_bridge.h:68:51:   required from ‘CallbackBridge<T, L>::CallbackBridge(v8::Local<v8::Function>, bool) [with T = Sass_Import**; L = void*]’
../src/custom_importer_bridge.h:13:112:   required from here
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
../src/callback_bridge.h:162:25: warning: ‘v8::Local<v8::Value> Nan::Callback::Call(int, v8::Local<v8::Value>*) const’ is deprecated [-Wdeprecated-declarations]
  162 |   bridge->callback->Call(argv_v8.size(), &argv_v8[0]);
      |   ~~~~~~~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../nan/nan.h:1568:3: note: declared here
 1568 |   Call(int argc, v8::Local<v8::Value> argv[]) const {
      |   ^~~~
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/sass_types/boolean.o.d.raw   -c -o Release/obj.target/binding/src/sass_types/boolean.o ../src/sass_types/boolean.cpp
In file included from ../src/sass_types/boolean.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/sass_types/color.o.d.raw   -c -o Release/obj.target/binding/src/sass_types/color.o ../src/sass_types/color.cpp
In file included from ../src/sass_types/color.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
../src/sass_types/color.cpp: In static member function ‘static Sass_Value* SassTypes::Color::construct(std::vector<v8::Local<v8::Value> >, Sass_Value**)’:
../src/sass_types/color.cpp:30:26: warning: this statement may fall through [-Wimplicit-fallthrough=]
   30 |       a = Nan::To<double>(raw_val[3]).FromJust();
      |           ~~~~~~~~~~~~~~~^~~~~~~~~~~~
../src/sass_types/color.cpp:33:5: note: here
   33 |     case 3:
      |     ^~~~
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/sass_types/error.o.d.raw   -c -o Release/obj.target/binding/src/sass_types/error.o ../src/sass_types/error.cpp
In file included from ../src/sass_types/error.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/sass_types/factory.o.d.raw   -c -o Release/obj.target/binding/src/sass_types/factory.o ../src/sass_types/factory.cpp
In file included from ../src/sass_types/factory.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/sass_types/list.o.d.raw   -c -o Release/obj.target/binding/src/sass_types/list.o ../src/sass_types/list.cpp
In file included from ../src/sass_types/list.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/sass_types/map.o.d.raw   -c -o Release/obj.target/binding/src/sass_types/map.o ../src/sass_types/map.cpp
In file included from ../src/sass_types/map.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/sass_types/null.o.d.raw   -c -o Release/obj.target/binding/src/sass_types/null.o ../src/sass_types/null.cpp
In file included from ../src/sass_types/null.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/sass_types/number.o.d.raw   -c -o Release/obj.target/binding/src/sass_types/number.o ../src/sass_types/number.cpp
In file included from ../src/sass_types/number.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
  g++ '-DNODE_GYP_MODULE_NAME=binding' '-DUSING_UV_SHARED=1' '-DUSING_V8_SHARED=1' '-DV8_DEPRECATION_WARNINGS=1' '-D_LARGEFILE_SOURCE' '-D_FILE_OFFSET_BITS=64' '-DOPENSSL_NO_PINSHARED' '-DBUILDING_NODE_EXTENSION' -I/home/ishertz/.node-gyp/10.24.1/include/node -I/home/ishertz/.node-gyp/10.24.1/src -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/config -I/home/ishertz/.node-gyp/10.24.1/deps/openssl/openssl/include -I/home/ishertz/.node-gyp/10.24.1/deps/uv/include -I/home/ishertz/.node-gyp/10.24.1/deps/zlib -I/home/ishertz/.node-gyp/10.24.1/deps/v8/include -I../../nan -I../src/libsass/include  -fPIC -pthread -Wall -Wextra -Wno-unused-parameter -m64 -O3 -fno-omit-frame-pointer -fno-rtti -fno-exceptions -std=gnu++1y -std=c++0x -MMD -MF ./Release/.deps/Release/obj.target/binding/src/sass_types/string.o.d.raw   -c -o Release/obj.target/binding/src/sass_types/string.o ../src/sass_types/string.cpp
In file included from ../src/sass_types/string.cpp:1:
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:839:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  839 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  840 |         v8::Isolate::GetCurrent(), target, func, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from ../../nan/nan.h:51:
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:854:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::String>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  854 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  855 |         v8::Isolate::GetCurrent(), target, symbol, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:170:50: note: declared here
  170 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘v8::Local<v8::Value> Nan::MakeCallback(v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’:
../../nan/nan.h:869:30: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, const char*, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
  869 |     return node::MakeCallback(
      |            ~~~~~~~~~~~~~~~~~~^
  870 |         v8::Isolate::GetCurrent(), target, method, argc, argv);
      |         ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:163:50: note: declared here
  163 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In member function ‘v8::Local<v8::Value> Nan::Callback::Call_(v8::Isolate*, v8::Local<v8::Object>, int, v8::Local<v8::Value>*) const’:
../../nan/nan.h:1648:43: warning: ‘v8::Local<v8::Value> node::MakeCallback(v8::Isolate*, v8::Local<v8::Object>, v8::Local<v8::Function>, int, v8::Local<v8::Value>*)’ is deprecated: Use MakeCallback(..., async_context) [-Wdeprecated-declarations]
 1648 |     return scope.Escape(node::MakeCallback(
      |                         ~~~~~~~~~~~~~~~~~~^
 1649 |         isolate
      |         ~~~~~~~                            
 1650 |       , target
      |       ~~~~~~~~                             
 1651 |       , callback
      |       ~~~~~~~~~~                           
 1652 |       , argc
      |       ~~~~~~                               
 1653 |       , argv
      |       ~~~~~~                               
 1654 |     ));
      |     ~                                      
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:177:50: note: declared here
  177 |                 NODE_EXTERN v8::Local<v8::Value> MakeCallback(
      |                                                  ^~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/node.h:91:42: note: in definition of macro ‘NODE_DEPRECATED’
   91 |     __attribute__((deprecated(message))) declarator
      |                                          ^~~~~~~~~~
../../nan/nan.h: In function ‘void Nan::AsyncQueueWorker(AsyncWorker*)’:
../../nan/nan.h:2068:7: warning: cast between incompatible function types from ‘void (*)(uv_work_t*)’ {aka ‘void (*)(uv_work_s*)’} to ‘uv_after_work_cb’ {aka ‘void (*)(uv_work_s*, int)’} [-Wcast-function-type]
 2068 |     , reinterpret_cast<uv_after_work_cb>(AsyncExecuteComplete)
      |       ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from /home/ishertz/.node-gyp/10.24.1/include/node/node.h:63:
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = node::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)]’:
/home/ishertz/.node-gyp/10.24.1/include/node/node_object_wrap.h:84:25:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<node::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<node::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
 9502 |                reinterpret_cast<Callback>(callback), type);
      |                ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h: In instantiation of ‘void v8::PersistentBase<T>::SetWeak(P*, typename v8::WeakCallbackInfo<P>::Callback, v8::WeakCallbackType) [with P = Nan::ObjectWrap; T = v8::Object; typename v8::WeakCallbackInfo<P>::Callback = void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)]’:
../../nan/nan_object_wrap.h:65:57:   required from here
/home/ishertz/.node-gyp/10.24.1/include/node/v8.h:9502:16: warning: cast between incompatible function types from ‘v8::WeakCallbackInfo<Nan::ObjectWrap>::Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<Nan::ObjectWrap>&)’} to ‘Callback’ {aka ‘void (*)(const v8::WeakCallbackInfo<void>&)’} [-Wcast-function-type]
  g++ -shared -pthread -rdynamic -m64  -Wl,-soname=binding.node -o Release/obj.target/binding.node -Wl,--start-group Release/obj.target/binding/src/binding.o Release/obj.target/binding/src/create_string.o Release/obj.target/binding/src/custom_function_bridge.o Release/obj.target/binding/src/custom_importer_bridge.o Release/obj.target/binding/src/sass_context_wrapper.o Release/obj.target/binding/src/sass_types/boolean.o Release/obj.target/binding/src/sass_types/color.o Release/obj.target/binding/src/sass_types/error.o Release/obj.target/binding/src/sass_types/factory.o Release/obj.target/binding/src/sass_types/list.o Release/obj.target/binding/src/sass_types/map.o Release/obj.target/binding/src/sass_types/null.o Release/obj.target/binding/src/sass_types/number.o Release/obj.target/binding/src/sass_types/string.o Release/obj.target/src/sass.a -Wl,--end-group 
  rm -rf "Release/binding.node" && cp -af "Release/obj.target/binding.node" "Release/binding.node"
make: 离开目录“/home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass/build”
gyp info ok 
Installed to /home/ishertz/桌面/OneTeach/onetech/node_modules/node-sass/vendor/linux-x64-64/binding.node
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@2.3.3 (node_modules/watchpack/node_modules/fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.3.3: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.2.13 (node_modules/watchpack-chokidar2/node_modules/fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.2.13: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@1.1.3 (node_modules/fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@1.1.3: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})

added 1030 packages from 645 contributors and audited 1147 packages in 175.668s

16 packages are looking for funding
  run `npm fund` for details

found 141 vulnerabilities (6 low, 49 moderate, 63 high, 23 critical)
  run `npm audit fix` to fix them, or `npm audit` for details
```