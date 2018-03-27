```IHitBox```
```int x```
```int y```
```int lenght```
```int height```
```bool IsHit(IHitBox other)```

`IEntity`
`IHitBox HitBox`
`void Draw()`
`void Update()`

`IObserver`
`Update()`

`IObserverSubject`
`Notify()`

`IEnemyFlyweight`
`UpdateEnemies()`
`--------------------------`

`IBulletFlyweight`
`UpdateBullets()`

`IPlayer: IEntity, IObserver`
`ChangePosition()`

`IEnemy: IEntity, IObserver, IEnemyFlyweight`

`IBullet: IEntity, IObserverSubject, IBulletFlyweight`

