> OnTeamVisibilityChanged
> * function OnTeamVisibilityChanged(Entity, NewState)
> 
> OnTrackingProjectileCreate
> * function OnTrackingProjectileCreate(path, shortname, sourceindex, targetindex, speed, index, IsAttack)
> 
> OnTrackingProjectileLocatedCreate
> * function OnTrackingProjectileLocatedCreate(path, shortname, sourceindex, targetindex, speed, index, sourceposition, targetposition, IsAttack)
> 
> OnTrackingProjectileDestroy
> * function OnTrackingProjectileDestroy(index, speed, sourceindex, targetindex, xyz1, xyz2)
> 
> OnLinearProjectileCreate
> * function OnLinearProjectileCreate(LinearProjectile projectile)
> 
> OnLinearProjectileDestroy
> * function OnLinearProjectileDestroy(index)
> 
> OnParticleCreate
> * function OnParticleCreate(entity, name, index)
> 
> OnParticleUpdateEntity
> * function OnParticleUpdateEntity(entity, controlpoint, position, index)
> 
> OnModifierCreate
> * function OnModifierCreate(modifier)
> 
> OnModifierDestroy
> * function OnModifierDestroy(modifier)
> 
> OnEntityCreate
> * function OnEntityCreate(entity)
> 
> OnEntityDestroy
> * function OnEntityDestroy(entity)
> 
> OnUpdate
> * function OnUpdate()
> 
> OnDraw
> * function OnDraw()
> 
> OnFrameStage
> * function OnFrameStage(int FrameStage)
> 
> OnKeyEvent
> * function OnKeyEvent(State, ButtonCode)
> * * if (ButtonCode == 0) then
> * * * return false
> * * end
> * ennd
> 
> OnGameEvent
> * function OnGameEvent(event)
> 