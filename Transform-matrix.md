Affine Space& Afiine transform(아핀 공간)  
===============================
affine plane과 affine space는 유클리드 공간의 affine 기하학적 성질을 일반화해서 만들어지는 구조로, 점좌표에서 점좌표를 빼서 vector를 얻거나 점좌표에 vector를 더해 다른 점좌표를 얻을 수 있습니다. 이를 affine transform 이라고 부릅니다.  
  
affine transform 은 유클리드 3차원 공간에서 좌표이동, 스케일, 회전 등을 간단한 4X4행렬식의 곱을 이용함여 변환하기 유용한 개념으로,vertex 및 오브젝트의 이동등에 사용한다.  
  
Unity에서는 이런 affine transform 공식을 누구나 쓸수 있게 transform method를 이용하여 쉽게 만들어 놓았다. 하지만 이 원리를 알면 native graphic framework들에 대한 대응이 가능하다.  
  
Transform,Rotation,Scale
==================================
**Transform**  
이동만 하면 됨으로 각각의 정점이 가지고 있는 값에 이동할 만큼의 값을 더해주면 된다.  
![](https://urbanbase.github.io/assets/20_01_Procedural_Modeling/14_mat02.png)  
**Rotation**  
![](https://urbanbase.github.io/assets/20_01_Procedural_Modeling/17_rot02.png)  
이 직사각형을 euler 각도 θ만큼 회전하였을때 P, Q의 위치를 P’, Q’라고 하면, 이 P’, Q’의 좌표는 P’(xcosθ - ysinθ, xsinθ + ycosθ), Q’(xcosθ, xsinθ)가 됩니다.  
여기서 주목할 점은(x ->xcosθ - ysinθ) 로 (y->xsinθ + ycosθ)로 변화 하였다는 점입니다.  
아래 공식을 그대로 대입하면...  
![](https://urbanbase.github.io/assets/20_01_Procedural_Modeling/18_rot03.png)  
이런 식으로 행렬로 표현 할 수 있습니다.  
![](https://urbanbase.github.io/assets/20_01_Procedural_Modeling/20_rot05.png)  
이제 나머지 과정은 쉽습니다.  
만약 x방향으로 회번을 하고 싶다면 변하는 것은 yz평면에서 변하기 때문에 y와 z만 변화시켜주면됩니다.  
![](https://urbanbase.github.io/assets/20_01_Procedural_Modeling/21_rot06.png)  
이런 식으로 나머지 y,z회전도 구하면 됩니다.  
![](https://urbanbase.github.io/assets/20_01_Procedural_Modeling/22_rot07.png)  
![](https://urbanbase.github.io/assets/20_01_Procedural_Modeling/23_rot08.png)  
**scale**  
정점들이 Scale 값에 따라 배수로 멀어져야함  
![scale](https://user-images.githubusercontent.com/101923824/159232721-bd702cf3-55b3-4e2d-b8a1-12757210e630.png)  
![](https://urbanbase.github.io/assets/20_01_Procedural_Modeling/24_scale.png)




