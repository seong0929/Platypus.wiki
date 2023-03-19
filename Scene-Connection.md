# 씬 연결하는 방법
## 준비
- 여러 씬
- 버튼
  - 씬에 스크립트 적용 후 onClick함수에 적용
- ![image](https://user-images.githubusercontent.com/50050003/226158800-17024262-0612-400b-9949-d2a3e448b19d.png)

## 스크립트
* using UnityEngine.SceneManagement가 필요
<pre>
<code>
using UnityEngine;
using UnityEngine.SceneManagement;

public class MoveScene : MonoBehaviour
{
    public void ToHome()
    {
        SceneManager.LoadScene("Home");  //씬 이름
    }
...
}
</code>
</pre>
## Build Settings
- File > Build Settings
- Add Open Scene 혹은 드래그를 통해 씬 추가
- ![image](https://user-images.githubusercontent.com/50050003/226158834-e44d186f-bb91-44d2-9add-0594c866810b.png)
