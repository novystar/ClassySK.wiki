A team class that keeps a registry of its own instances and auto updates the display prefix of new members. This example also demonstrates the use of a factory constructor method for custom behavior.
```ts
class Team:
	options:
		external creation: false

	public teamColor: string
	public name: string
	private members: players

	public static teams: class instances

	public static createTeam(name: string, color: string) :: class instance:
		set {_newTeam} to new instance of Team:
			name: {_name}
			teamColor: {_color}

		add {_newTeam} to Team::teams
		return {_newTeam}

	public static getTeam(name: string) :: class instance:
		loop Team::teams:
			if loop-value::name is {_name}:
				return loop-value

	public addMember(p: player):
		add {_p} to self::members
		set prefix of {_p} to "&7[%self::teamColor%%self::name%&7] %self::teamColor%"

	public removeMember(p: player):
		remove {_p} from self::members
		reset prefix of {_p}

	public getMembers(p: player) :: players:
		return self::members

	public isMember(p: player) :: boolean:
		if self::members contains {_p}:
			return true
		return false
```