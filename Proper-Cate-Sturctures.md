# What?
Yes, Cate has a few recommended structures.

For small projects
```
include/
	|_ .h/hpp here
src/
	|_ .c/.cpp here
build.cate
```

(can be made with `mkdir -p src include; touch build.cate`)

For large projects
```
cate/
	|_ catefiles here
include/
	|_ .h/hpp here
src/
	|_ .c/.cpp here
.catel
```

(can be made with `mkdir -p src include cate; touch .catel cate/build.cate`)

# Why?
These structures ensure a nice and easy standard which enforces modern practices. Cate can automatically detect things such as the include path, saving a bit of time in the catering process.

Using these structures allows for quicker and easier development.

# Creating libraries with these structures:
The following structure is what we use:
```
cate/
	|_ catefiles here
include/
	|_ libNAME
		|_ .h/hpp here
src/
	|_ libNAME
		|_ .c/.cpp here
.catel
```