# API
## 능력 만들기
> 아래는 능력의 기본 틀입니다.

    @AbilityManifest(Name = "능력 이름", Rank = Rank.A)
	public class Ability extends AbilityBase {
	
		public Ability(Participant participant) {
			super(participant,
			             ChatColor.translateAlternateColorCodes('&', "&f능력 설명"),
                                 ChatColor.translateAlternateColorCodes('&', "&f능력 설명"));
		}
		
		@Override
		public boolean ActiveSkill(MaterialType mt, ClickType ct) {
			// TODO Auto-generated method stub
			return false;
		}
		
		@Override
		public void PassiveSkill(Event event) {
			// TODO Auto-generated method stub
		}
		
	        @Override
	        public void TargetSkill(MaterialType mt, Entity entity) {
			// TODO Auto-generated method stub
                }
	
		@Override
		public void onRestrictClear() {
			// TODO Auto-generated method stub
		}
		
	}

**ActiveSkill** : 액티브 능력을 만들 때 사용합니다.
* MaterialType
  * Iron_Ingot
  * Gold_Ingot
* ClickType
  * RightClick
  * LeftClick

**PassiveSkill** : 패시브 능력을 만들 때 사용합니다.
* Event
  * PlayerMoveEvent
  * BlockBreakEvent
  * ProjectileHitEvent
  * ProjectileLaunchEvent
  * EntityDamageEvent
  * PlayerDeathEvent

> 추가적으로 필요한 Event는 `GameListener.registerPassive(Class<? extends Event> event)`로 등록하시면 됩니다.

**TargetSkill** : 타겟팅 능력을 만들 때 사용합니다.
* MaterialType : 대상을 타격할 때 사용한 아이템
  * Iron_Ingot
  * Gold_Ingot
* Entity : 타격한 대상.
           허공을 타격했을 경우 null이 될 수 있습니다. null일 경우에 쿨타임을 보여주는 식으로 해두시면 됩니다.

**onRestrictClear** : 능력이 활성화될 때 호출됩니다.

## 타이머
> 타이머는 세가지 종류가 있습니다.
* TimerBase
  * 기본적인 타이머입니다.
  * 일반 타이머와 반전 타이머의 두가지 형태가 있으며, 타이머 중 가장 범용성이 좋은 타이머입니다.
* CooldownTimer
  * TimerBase를 상속받는 쿨타임 타이머입니다.
  * 쿨타임을 관리하는데 사용되며, `isCooldown()` 메소드를 호출하면 플레이어에게 쿨타임 안내 메시지를 전송합니다.
* DurationTimer
  * TimerBase를 상속받는 지속 스킬 타이머입니다.
  * 지속 스킬을 관리하는데 사용되며, `isDuration()` 메소드를 호출하면 플레이어에게 지속 시간 안내 메시지를 전송합니다.
  * 지속 시간이 끝나면 CooldownTimer를 시작시킵니다.
> `isCooldown()` 메소드와 `isDuration()` 메소드는 플레이어에게 안내 메시지를 전송하는 동시에 boolean을 반환합니다.