# 2.Conceptual Design And Product Architecture.

## 2.1Establishing Functons

|Sl No.|Functions|
|---|----------------------------------------------------------------------------|
|1|Holding coins|
|2| Accepting a coin|
|3| Move the coin to sorting section|
|4|sort the coins in thier particular section|
|5|Detecting a coin|
|6|store the coins in thier particular section|
|7|Collect the sorted coins|
|8|Count the coins|
|9|Display the amount|
|10|Indicate the user once the process is done|

## 2.2 Function Tree 
![Function tree](https://user-images.githubusercontent.com/77372227/106390724-c0fc9d80-640f-11eb-9c2a-07e80da68f77.png))

## 2.3 Function Clustering
![Function Clustering](https://user-images.githubusercontent.com/77372227/106391006-2dc46780-6411-11eb-980b-265aeb98e9cc.png))

## 2.4 Subsystems Identified
1. Sorting of coin unit
1. Sensing the coin unit
1. Displaying the total amount unit

# morphological chart
|function|means 1|means 2|means 3|means 4| means 5|
|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
|sense the coins|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTpdrdRimNej394nQIOMQK8_bQN3UrhHua8qLlRux93VSXKCxQkah-SpdVana9PB42UoAE9W8jJTgQ&usqp=CAc)  Ir sensor|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSBhZi94xELmp3pO5bE2XXfvvvuxNYvFVPC-w&usqp=CAU) Light sensor|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTJ8miRfPHj7oPEKEK5juB50DTgPYVR074nAw&usqp=CAU) Ultra sonic sensor|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcStf_4GXxhBOOkJWsYGKE7fovenQ1hOpmgZp8zk4lGLtiEHi3hOLJLk0e7JmfPwt7FwsA5rTN4&usqp=CAc) Touch sensor|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQsGAldO6ZDmSeD7snYrjaOgRtaUW9_tajCAQ&usqp=CAU) Proximity sensor|
|Mechanism of sorting|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ_ImyHTsipnKDnhi82X03BEsMbNP_-80aXeA&usqp=CAU) Sorting by gravity mechanism(vertical insertion of coins)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQq_H7p23RiK360DRRnedJZ0zKYCqOjRdwPbw&usqp=CAU) Sorting by gravity mechanism(horizontal insertion of coins)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR-_6_gVqNYeVaMj_CCm4Vzj2eseTC7crZzpg&usqp=CAU) Sorting coins by mechanical power|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSfAQXZpR39_jKT2TZTstWOmpiXlL6x7Mcw6g&usqp=CAU) Electric coin sorter|
|Processing(Detecting the coin and calculating  the amount)|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQZ87eKqdX5motpg00JaFuZt1Vg-4Hs8amFWA&usqp=CAU) Arduino programming|
|Display the amount|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQlDuRDu7Zn7V0-4mW4UzSOIypdtaCQLlwo9g&usqp=CAU) Lcd display|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSRH-8JsOX_6d73F9R3MHfNZe6TvfIh5S_FiA&usqp=CAU) Led display|
|Srore the coins|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS6jQhpCgWC5tAyDruY8Ic52Orf96FLv8e3mQ&usqp=CAU) Section based storage|![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS40q7tsoKIfX6jVDG4NuaABmlh6n55yXx5VA&usqp=CAU)   Bag based storage|


 

-------------