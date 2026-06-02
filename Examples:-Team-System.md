```vb
class Team:
	public teamColor: string
	public name: string
	private members: players
	public static teams: classes

	public static createTeam(name: string, color: string) :: class:
		set {_newTeam} to new instance of Team 

		set {_newTeam}::name to {_name}
		set {_newTeam}::teamColor to {_color}
		add {_newTeam} to Team::teams

		return {_newTeam}

	public static getTeam(name: string) :: class:
		loop Team::teams:
			if loop-value::name is {_name}:
				return loop-value

	public addMember(p: player):
		add {_p} to instance::members
		set prefix of {_p} to "&7[%instance::teamColor%%instance::name%&7] %instance::teamColor%"

	public removeMember(p: player):
		remove {_p} from instance::members
		reset prefix of {_p}

	public getMembers(p: player) :: players:
		return instance::members

	public isMember(p: player) :: boolean:
		if instance::members contains {_p}:
			return true
		return false
```