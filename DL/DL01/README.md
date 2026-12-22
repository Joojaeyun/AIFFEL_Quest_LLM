# AIFFEL Campus Online Code Peer Review Templete
- 코더 : 주재윤
- 리뷰어 : 송민나


# PRT(Peer Review Template)
- [ ]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**

     프로젝트 1:
<img width="1187" height="191" alt="image" src="https://github.com/user-attachments/assets/6d393d00-45be-4c32-8765-5359ae2d111c" />
<img width="618" height="639" alt="image" src="https://github.com/user-attachments/assets/7f4ce19c-934c-4645-a214-e8968629cdc0" />
저와 동일한 값으로 Learning_Rate랑 반복 횟수를 조정하신 것 같습니다. 성공적으로 MSE값을 3000 이하로 낮췄습니다.


     프로젝트 2:
<img width="1187" height="191" alt="image" src="https://github.com/user-attachments/assets/94c4278c-9e1a-4358-95b4-a3f0be19e321" />
<img width="544" height="241" alt="image" src="https://github.com/user-attachments/assets/a33f020f-6be2-46b2-a314-1745364bceb7" />
<img width="1425" height="595" alt="image" src="https://github.com/user-attachments/assets/c41fd590-bea0-43df-bdd7-519331acc87d" />
feature을 추가하고, 대여량에서 음수를 없애서 더 유효한 그래프를 만들었습니다. RMSE 값이 150 이하입니다.

    
    
- [ ]  **2. 전체 코드에서 가장 핵심적이거나 가장 복잡하고 이해하기 어려운 부분에 작성된 
주석 또는 doc string을 보고 해당 코드가 잘 이해되었나요?**
<img width="628" height="339" alt="image" src="https://github.com/user-attachments/assets/593b52df-3670-4779-aab6-34519409bb09" />
<img width="1161" height="631" alt="image" src="https://github.com/user-attachments/assets/09d2fc0b-58e8-498b-a3f9-a44c53f9ecc0" />
프로젝트마다 주석을 코드 별로 상세하게 달아주셔서 이해하기 쉬웠습니다.
        
- [ ]  **3. 에러가 난 부분을 디버깅하여 문제를 해결한 기록을 남겼거나
새로운 시도 또는 추가 실험을 수행해봤나요?**
여러 차례 다른 값의 시행착오를 반복해보셨다고 말씀하셨습니다.

        
- [ ]  **4. 회고를 잘 작성했나요?**
회고가 적혀있진 않았지만, 발표 시에 어떤 점이 어려웠는지 공유 받았습니다.
수식을 새로 짜거나 코드를 더 추가하지 않는 이상, 일정 수치 이하로 떨어지는 것 어려울 것 같다고 말씀하셨습니다.
        
- [ ]  **5. 코드가 간결하고 효율적인가요?**
잘 작성되어 있습니다. 1, 2번 스크린샷 참고.


# 회고(참고 링크 및 코드 개선)
```
X = train[features] 에 pd.get_dummies 로 원-핫인코딩을 해주면 month 같은 요소를 단순 숫자가 아닌 1월, 12월로 나눠서 학습시킬 수 있어서 좀 더 RSME 값을 떨어뜨릴 수 있을 것 같습니다.
전체적으로 y값이 음수로 나오는 것을 방지하는 등, 현실적인 부분을 고려한 개선이 좋았습니다.
```
