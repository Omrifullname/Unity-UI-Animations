using UnityEngine;

public class ParticleTrigger : MonoBehaviour
{
    // Drag your Particle System here in the Inspector
    [SerializeField] private ParticleSystem particleSystemToPlay;

    // This is the function we will call from the Animation Event
    public void PlayParticleEffect()
    {
        if (particleSystemToPlay != null)
        {
            particleSystemToPlay.Play();
        }
        else
        {
            Debug.LogWarning("Particle System not assigned!");
        }
    }
}