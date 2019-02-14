# API
## 능력 만들기
> 아래는 능력의 기본 틀입니다.

	public class Ability extends AbilityBase {
	
		public Ability(Player player) {
			super(player, "능력 이름", Rank.A,
					ChatColor.translateAlternateColorCodes('&', "&f능력 설명"));
		}
		
		@Override
		public boolean ActiveSkill(ActiveMaterialType arg0, ActiveClickType arg1) {
			// TODO Auto-generated method stub
			return false;
		}
		
		@Override
		public void PassiveSkill(Event arg0) {
			// TODO Auto-generated method stub
		}
		
		@Override
		public void onRestrictClear() {
			// TODO Auto-generated method stub
		}
		
	}

**ActiveSkill** : 액티브 능력을 만들 때 사용합니다.
* ActiveMaterialType
  * Iron_Ingot
  * Gold_Ingot
* ActiveClickType
  * RightClick
  * LeftClick

**PassiveSkill** : 패시브 능력을 만들 때 사용합니다.
* Event
  * PlayerMoveEvent
  * BlockBreakEvent
  * ProjectileHitEvent
  * ProjectileLaunchEvent
  * EntityDamageEvent

> 추가적으로 필요한 Event가 있다면,
`GameListener.registerPassive(Class<? extends Event> event)`
로 등록하시면 됩니다.

**onRestrictClear** : 능력이 활성화될 때 호출됩니다.