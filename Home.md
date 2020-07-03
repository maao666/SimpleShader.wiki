# Simple Shader

Simple shader displays a circular shape with the Phong Illumination Model for point and directional lights.

![7.png](https://github.com/maao666/SimpleShader/blob/master/Wiki/Images/7.png)

Command line option to create:

`./shader -ks 0.5 0.5 0.5 -kd 0.5 0.5 0.5 -dl 1 1 1 1 1 1 -pl 0 1 1 0.8 0.2 0.8 -sp 2 -pl -1 -1 1 0.5 0.5 0.8 -pl -0.5 1 1 0.8 0.3 0.2 -pl -1 1 1 0.1 0.8 0.2 -pl -1 -1 -1 0.1 0.1 0.5 -pl 1 1 1 0.1 0.1 0.2`

## Sample Images

`./shader -pl 1 2 2 1 1 1 -kd 0.5 0.5 0.5`

![1.png](https://github.com/maao666/SimpleShader/blob/master/Wiki/Images/1.png)

`./shader -ks 0.8 0.8 0.8 -dl 1 1 1 1 1 1`

![2.png](https://github.com/maao666/SimpleShader/blob/master/Wiki/Images/2.png)

`./shader -ks 0.8 0.8 0.8 -kd 0.5 0.5 0.5 -dl 0 -1 -1 1 0.8 0.8`

![3.png](https://github.com/maao666/SimpleShader/blob/master/Wiki/Images/3.png)

`./shader -ks 0.5 0.5 0.5 -kd 0.5 0.5 0.5 -dl -1 1 -1 1 1 1 -pl 0 1 1 0.8 0.2 0.8 -sp 800`

![4.png](https://github.com/maao666/SimpleShader/blob/master/Wiki/Images/4.png)

`./shader -ks 0.5 0.5 0.5 -kd 0.5 0.5 0.5 -dl -1 1 -1 1 1 1 -pl 0 1 1 0.8 0.2 0.8 -sp 20 -spu 1 -spv 400`

![5.png](https://github.com/maao666/SimpleShader/blob/master/Wiki/Images/5.png)

`./shader -ks 0.5 0.5 0.5 -kd 0.5 0.5 0.5 -dl 1 1 1 1 1 1 -pl 0 1 1 0.8 0.2 0.8 -sp 2 -pl -1 -1 1 0.5 0.5 0.8`

![6.png](https://github.com/maao666/SimpleShader/blob/master/Wiki/Images/6.png)


## Compiling

```shell
mkdir build
cd build
cmake ..
make
./shader
```

## Command Line Options

* -ka r g b

This is the ambient color coefficients of the sphere material. The parameters r g b are numbers between 0 and 1 inclusive.

* -kd r g b

This is the diffuse color coefficients of the sphere material. The parameters r g b are numbers between 0 and 1 inclusive.

* -ks r g b

This is the specular color coefficients of the sphere material. The parameters r g b are numbers between 0 and 1 inclusive.

* -spu pu

This is the power coefficient on the specular term in the u direction for an anisotropic material.
It is a number between 0 and max_float.

* -spv pv

This is the power coefficient on the specular term in the v direction for an anisotropic material.
It is a number between 0 and max_float.

* -sp p

This is the power coefficient on the specular term for an isotropic material. It is a number between 0 and max_float. (i.e. the same as setting pu and pv the same value.)

* -pl x y z r g b

This adds a point light to the scene. The x y z values are the location of the light. The r g b values are it's color. Note that the x y z values are relative to the sphere. That is, the center of the sphere is at the origin and the radius of the sphere defines one unit of length. The Y direc- tion is UP, the X direction is to the right on the screen, and the Z direction is "in your face." The r g b value are between 0 and max_float, NOT between 0 and 1 (that is, the r g b values en- code the brightness of the light).

* -dl x y z r g b

This adds a directional light to the scene. The x y z values are the direction that the light points in. The r g b values are it's color.
