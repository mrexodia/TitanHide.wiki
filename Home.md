**This information is outdated!**

# Setting up the environment (VS2010)

1. Download & Install [Windows Driver Kit v7.1.0](http://www.microsoft.com/en-us/download/details.aspx?id=11800);
2. Download & Install [VirtualBox](https://www.virtualbox.org);
3. Download an ISO file of the OS you want to develop on (XP-8, x32/x64);
4. Install the OS in a new virtual machine;
5. Download & Install [VisualDDK](http://articles.sysprogs.org/visualddk/firstdriver) (Make sure to follow ALL directions very carefully);
6. Create a simple test driver (just follow the guide completely), to verify that the environment is working correctly;
7. Clone the repository and load the solution file;
8. Start compiling and testing.

Remark: When testing on x64 systems, you need to sign your files, see [this](http://msdn.microsoft.com/en-us/library/windows/hardware/ff547649(v=vs.85).aspx)