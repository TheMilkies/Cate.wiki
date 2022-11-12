To create more targets, simply create more catefiles in the `cate` directory.

An example for a multi-library project
```
cate/
	|_ castle_static.cate
	|_ castle_dynamic.cate
	|_ thorn_static.cate
	|_ thorn_dynamic.cate
	|_ all.cate
	|_ build.cate

include/
	|_ castle/
	|_ thorn/
src/
	|_ libcastle/
	|_ libthorn/
	|_ main.c
.catel```