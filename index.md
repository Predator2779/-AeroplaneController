# Презентация AeroplaneController

[ForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/ru2MWhUden)

[ForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/ru2MWhUden)

[CalculateForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/8BxKJMnfVi)

[ForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/ru2MWhUden)

[ForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/ru2MWhUden)

[CalculateForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/8BxKJMnfVi)

[ForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/ru2MWhUden)

[ForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/ru2MWhUden)

[CalculateForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/8BxKJMnfVi)

[ForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/ru2MWhUden)

[ForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/ru2MWhUden)

[CalculateForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/8BxKJMnfVi)

## План презентации

* Описание основных полей
* Демонстрация временной диаграммы скрипта
* Инструкция по применению основных функций
* Рекомендация по улучшению кода (Конфиг с параметрами для разновидностей самолетов)



## Примеры диаграмм

![](assets/-dqb3eBaIGHc05oMREERGzE67J7DDOLijgEN852-OHo=.svg)

![](assets/TNK6WvG9Zwnfp1jdq58yOuf5gIXTfelwn1791B6pALE=.jpeg)

![](assets/hq3rgqBkScPmtX-wqCY-HwR2sRH5_Aqd9NIiiYFe_QQ=.png)

## Поля

* [m\_MaxEnginePower ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/Z2QD8fuoiz) - максимальная мощность двигателя
* [m\_Lift](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/02mNF4HO-M) - модификатор подъемной силы, создаваемой самолетом, движущимся вперед
* [m\_ZeroLiftSpeed ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/VraUlSuTIv) - cкорость, с которой подъемная сила больше не применяется
* [m\_RollEffect ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/z4vc5DTLup) - модификатор силы крена (умножаемый на ввод крена)
* [m\_PitchEffect ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/Sd3sJuZ3hf) - модификатор силы тангажа (умножаемый на ввод тангажа)
* [m\_YawEffect ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/nH-ManhIsH) - модификатор силы рыскания (умножаемый на ввод рыскания)
* [m\_BankedTurnEffect ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/zFDHhIO6YL) - модификатор поворота вокруг вертикальной оси при выполнении поворота с креном
* [m\_AerodynamicEffect ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/6U1pwb5k-u) - модификатор влияния аэродинамики на скорость самолета
* [m\_AutoTurnPitch ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/JAIaBta574) - модификатор влияния на изменение тангажа, при крене
* [m\_AutoRollLevel](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/3Q4AcQ45v7) - модификатор автоматического выравнивания крена по окончании ввода
* [m\_AutoPitchLevel ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/N8vblmVoRJ) - модификатор автоматического выравнивания тангажа по окончании ввода
* [m\_AirBrakesEffect ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/0v4ikqi3ra) - модификатор влияния торможения на лобовое сопротивление
* &#x20;[m\_ThrottleChangeSpeed ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/IzqZ_bJSIc) - модификатор ускорения самолета
* [m\_DragIncreaseFactor](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/LE0s3h8T6b) - модификатор увеличения сопротивления встречного воздуха с ростом скорости самолета
* [m\_MaxSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/qL1uQJQNuN) - величина максимальной скорости самолета



## Свойства

* [Altitude](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/W2mUe__mGh) - высота самолета над поверхностью
* [Throttle](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/upbeC_HV8L) - величина тяги самолета
* [AirBrakes ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/Z8CB92ap3x) - задействовано ли торможение
* [ForwardSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/AGhj7xORud) - текущая скорость самолета
* [EnginePower ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/H7gUV7t9yZ) - мощность двигателя
* [MaxEnginePower](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/RBBiyjQygd) - максимальная мощность двигателя
* [RollAngle](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/XGuxrlwqrb) - угол крена
* [PitchAngle ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/0kLQw7XOk6) - угол тангажа
* [RollInput](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/dsCQUBsbhy) - ввод крена
* [PitchInput](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/6LYR5hQDKf) - ввод тангажа
* [YawInput](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/Wpd3f-fGv8) - ввод рыскания
* [ThrottleInput](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/33tRPX3J1I) - ввод тяги
* [MaxSpeed](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/Wo0N9hqiWz) - максимальная скорость
* [AerodynamicEffect](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/7O_kptneZH) - влияние аэродинамики



## Приватные поля

* [m\_OriginalDrag ](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/RrlEzbuf3A) - начальное сопротивление воздуха
* [m\_OriginalAngularDrag](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/t13KN8wIpr) - начальное угловое сопротивление
* [m\_AeroFactor](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/cTk1s55Njm) - величина, влияющая на аэродинамику самолета
* [m\_Immobilized](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/Nxe8UY9ehj) - переменная для обездвиживания самолета
* [m\_BankedTurnAmount](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/dkFewfVCxk) - величина увеличения тангажа при крене
* [m\_Rigidbody](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/UOgXnqgiy2) - кэшированная ссылка на твердый объект
* [m\_WheelColliders](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/lOh4SdhVBm) - массив колесных коллайдеров



## Методы

&#x20;   [Start - базовый метод монобеха](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/OacPgCKl4v)

&#x20;   [Move - точка входа контроллера самолета](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/XkZJvysU9N)

&#x20;   [ClampInputs - метод фиксации ввода (от -1 до 1)](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/Zx5J3iSEaH)

&#x20;   [CalculateRollAndPitchAngles - метод расчета и присвоения углов крена и тангажа](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/BE-mClWcpl)

&#x20;   [AutoLevel - метод коррекции углов самолета, по окончании ввода](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/ASY_fqOOS9)

&#x20;   [CalculateForwardSpeed- метод расчета поступательной скорости](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/4akCLm5UGu)

&#x20;   [ControlThrottle - метод контроля тяги самолета](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/8DOqlgpXnv)

&#x20;   [CalculateDrag - метод расчета сопротивления воздуха](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/uVIwM-e0eR)

&#x20;   [CaluclateAerodynamicEffect - метод расчета аэродинамического эффекта](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/ZXKWcPAyV0)

&#x20;   [CalculateLinearForces - метод суммирования и применения линейных сил на объект](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/rkZPtuMabb)

&#x20;   [CalculateTorque - метод суммирования и применения линейных сил на объект](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/LR_gL09bB-)

&#x20;   [CalculateAltitude - метод расчета высота самолета](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/PaP5iDnK5k)

&#x20;   [LimitVelocity - метод ограничения скорости](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/lOjhINtHZ7)

&#x20;   [Immobilize - метод обездвиживания самолета](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/wvD0CrnyXK)

&#x20;   [Reset - метод, обратный обездвиживанию](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/GDw4btRfpQ)



## Временная диаграмма



![](assets/S2-KwgWchMdIRWqGiDmv0BCu5GCfhFVKebgANnv5oI0=.png "Первая версия")

![](assets/guu0nmaAJrmQJePiABZxSppmuoTXH4OkGDivE6Jwa0A=.png "Light")

![](assets/pTHXNkw9ocLm3iHxXw92FcYINucJO7-lNPdc6v8CV0k=.png "Dark")



##

[Расчет полета](file:///workspace/e29d348d-e2b2-4077-abd5-a75020aa9e57/kS43he3B9d)
