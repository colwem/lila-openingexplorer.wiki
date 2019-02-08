Welcome to the lila-openingexplorer wiki!


What I had to do to get this working

Install kyoto-cabinet
brew install kyoto-cabinet

This did not give the libjkyotocabinet.so file that I seem to need for java bindings

Install java package from https://fallabs.com/kyotocabinet/javapkg/

Follow instructions for that package here: https://fallabs.com/kyotocabinet/javadoc/

None of the instructions actually worked as is.  ./configure failed because it couldn't find `jni.h`.
To fix this you pass `CPPFLAGS="-I/System/Library/Frameworks/JavaVM.framework/Versions/Current/Headers ./configure`.  Then fails because it can't find `jni_md.h`.  This file is located @ `/Library/Java/JavaVirtualMachines/jdk1.8.0_201.jdk/Contents/Home/include/darwin/jni_md.h` and doing
`sudo cp /Library/Java/JavaVirtualMachines/jdk1.8.0_201.jdk/Contents/Home/include/darwin/jni_md.h /Library/Java/JavaVirtualMachines/jdk1.8.0_201.jdk/Contents/Home/include` allowed make to work.  Then `make check` fails apparently because of homebrews install of libJPEG and libTIFF.  Removing those packages allows `make check` to pass but obviously this will break other stuff.

At the end of all that I still don't have a `libjkyotocabinet.so`!
