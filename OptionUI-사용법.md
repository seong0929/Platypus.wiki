# OptionUI 프리팹 사용법
## 세팅
- SoundManager를 미리 계층창에 있어야 한다. 아래와 같이 위치 상관없이 스크립트를 추가해야한다.
  - ![image](https://github.com/seong0929/Platypus/assets/50050003/f24bc153-887a-4544-90d5-6666cfea656a)

- 해당 프리팹은 캔버스 하위에 위치해야 한다.
  - ![image](https://github.com/seong0929/Platypus/assets/50050003/f6a3a976-ebb8-490f-81ae-e691a38e8151)
- 계층창에 EventSystem이 있어야 한다. (유니티에서 Canvas 만들 시 기본 제공하는 상호작용 오브젝트)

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
- 언어 설정은 논의 필요