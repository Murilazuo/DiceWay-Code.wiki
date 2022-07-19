# Dice

## Dice : MonoBehaviour
Classe responsável por controlar o comportamento do dado no estágio 3D.
### Métodos:
#### CreateMarker()
Instancia e inicializa um prefab com a classe `Marker`. É chamado na primeira colisão do `Dice` com qualquer outro objeto.
```c#
void CreateMarker(){
        if(marker == null){
            marker = Instantiate(markerPrefab,transform.position,Quaternion.identity).GetComponent<Marker>();
            marker.SetFollow(transform);
        }
    }
```

#### Throw(Vector3 dir, float force)
Recebe um `Vector3` que indicará a posição que o `Dice` será lançado e um float com a força que será lançado. Desativa `isKinematic` do `RigidBody` para que o objeto seja afetado pela física. remove o `parent` do objeto. Por fim adiciona uma força igual a direção vezes a força.
```c#
    public void Throw(Vector3 dir,float force){
        soundManager.PlayOneShotAudio("Throw");

        rig.isKinematic = false;    
        Vector3 direction = dir * force;
        transform.SetParent(null);

        rig.AddForce(direction);
    }
```
## DiceData
Classe responável por armazenar os dados de posição e face voltada para cima do dado.

## ThrowDice : MonoBehaviour

## Marker : MonoBehaviour