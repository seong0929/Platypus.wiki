# OptionUI 프리팹 사용법
## 세팅
- SoundManager를 미리 계층창에 있어야 한다. 아래와 같이 위치 상관없이 스크립트와 AudioSource 컴포넌트를 추가해야한다.

![image](https://github.com/seong0929/Platypus/assets/50050003/80b8c71f-168f-42eb-b434-f5ec194c12f3)

- 해당 프리팹은 캔버스 하위에 위치해야 한다.

![image](https://github.com/seong0929/Platypus/assets/50050003/f6a3a976-ebb8-490f-81ae-e691a38e8151)

## 사용법
- 사운드
<pre>
<code>
// 배경 음악 클립 재생
AudioClip bgmClip = /* 사용할 배경 음악 AudioClip 할당 */;
SoundManager.instance.PlayBGM(bgmClip);

// 배경 음악 정지
SoundManager.instance.StopBGM();

// 사운드 이펙트 클립 재생
AudioClip soundEffectClip = /* 사용할 사운드 이펙트 AudioClip 할당 */;
SoundManager.instance.PlaySoundEffect(soundEffectClip);
</code>
</pre>