Welcome to the script wiki!
![image](https://user-images.githubusercontent.com/98588383/216494186-62d84a75-188e-4243-ac26-e0ce36066bb1.png)
![image](https://user-images.githubusercontent.com/98588383/216494289-0d9324ae-089a-43ef-b250-868ca429cf6c.png)
$0 : 첫번째 문자열이 저장되기 때문에 실행 명령어인 ./s_var.sh를 저장
    ./s_var.sh  a  b  c  d  e

$1, $2 : 실행 명령어를 제외, 차례대로 위치에 따라 매개변수를 저장
   ./s_var.sh  a  b  c  d  e

$* : 모든 위치 매개변수를 담은 문자열 저장
   ./s_var.sh  a  b  c  d  e

$@ : $1 ~ $N 위치의 매개변수를 저장
   ./s_var.sh  a  b  c  d  e

$# : 위치 매개변수 개수 5개를 저장
   ./s_var.sh  a  b  c  d  e

$? : 최근 명령어의 종료 상태 저장
   (0) -> 명령어 종료 상태 정상

$$ : 스크립트의 PID 저장
 
![image](https://user-images.githubusercontent.com/98588383/216494462-15f9ac37-916c-4db8-aeaf-3b549e909ab7.png)
![image](https://user-images.githubusercontent.com/98588383/216494515-399025c2-1aa6-4f32-a803-18d3d7ed3fd8.png)
![image](https://user-images.githubusercontent.com/98588383/216494565-ef9ab638-591c-42bb-a488-f0bf6b98d802.png)
