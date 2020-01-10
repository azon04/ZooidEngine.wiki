Math library contains all 3D Math data structures and operations needed by the game engine.

# Vector
Different from other game engines, the vector in Zooid Engine is represented using row vector.

Below are all basic structures for vector for 2, 3, and 4 dimensions. All of them have basic operations, such as addition, subtraction, dot product, component-wise multiplication, and division. 

## Vector2
As the name mentioned, this is a basic structure for representing vector in 2 dimensions.

## Vector3
This is a basic structure for vector in 3 dimensions. Vector3 has an additional operation with other Vector3 called cross-products. The result of cross products is a vector that is perpendicular to both Vector3 that being cross-product. Depending on handedness of the engine, the direction of the result can be determined.

## Vector4
The last in the Vector data structures is Vector4. Vector4 is representing vector in 4 dimensions. Vector4 mostly useful because it can be multiplied easily using Transformation Matrix, which is Matrix4x4. Depending on the fourth component, Vector3 can be transformed into Vector4. If the fourth component is 1, the vector in Matrix multiplication as a point in 3D space. If it is 0, we treat the vector in Matrix multiplication as an actual vector (that has no position, just direction, and length).

# Matrix

## Matrix 3x3

## Matrix 4x4

# Quaternion

# Plane Equation

# Other Math Operations


