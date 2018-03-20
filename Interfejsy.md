_IHitBox_
_int x_
_int y_
_int lenght_
_int height_
_bool IsHit(IHitBox other)_

IEntity
IHitBox HitBox
void Draw()
void Update()

IObserver
Update()

IObserverSubject
Notify()

------------------------

IEnemyFlyweight
UpdateEnemies()

IBulletFlyweight
UpdateBullets()

IPlayer: IEntity, IObserver
ChangePosition()

IEnemy:IObserver, IEnemyFlyweight

IBullet: IObserverSubject, IBulletFlyweight

