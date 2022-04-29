## Spawning Particles

````java
public class Example extends JavaPlugin {

    ParticleSpawner spawner = new ParticleSpawner();

    public void someMethod(Player p) {

        //ParticleSettings(Particle, Location, Count, OffsetX, OffsetY, OffsetZ, Speed)
        ParticleSettings set = new ParticleSettings(Particle.FLAME, p.getLocation(), 10, 0.2, 0.2, 0.2, 0);
        
        spawner.spawnParticle(p, set);//Spawn particles for only one player
        spawner.spawnParticleInRadius(set, 10);//Spawn particles in 10 block radius
        spawner.spawnParticleWorld(set);//Spawn particles in world for all palyers
        
    }

}
````