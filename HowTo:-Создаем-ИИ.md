## Базовый функционал
- Берем любой префаб персонажа из ассет пака
- Вешаем на префаб Network компоненты: ```NetworkIdentity```, ```NetworkTransform```, ```NetworkAnimator```
- Ставим галочку на ```ClientAuthority``` в ```NetworkTransform``` и ```NetworkAnimator```
- Линкуем ```Animator``` префаба с ```NetworkAnimator```

## GOAP функционал
- Вешаем ```GoapAgent``` на префаб
- Вешаем класс, реализующий интерфейс ```IGoap```
- Вешаем доступные персонажу ```GoapAction``` на префаб
