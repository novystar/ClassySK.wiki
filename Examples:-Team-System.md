```vb
class team:
	field teamColor: string
	field name: string
	private field members: players
	static field teams: classes

	static method createTeam(name: string, color: string) :: class:
		set {_newTeam} to new instance of team

		set {_newTeam}::name to {_name}
		set {_newTeam}::teamColor to {_color}
		add {_newTeam} to [team]::teams

		return {_newTeam}

	static method getTeam(name: string) :: class:
		loop [team]::teams:
			if loop-value::name is {_name}:
				return loop-value

	method addMember(p: player):
		add {_p} to instance::members
		set prefix of {_p} to "&7[%instance::teamColor%%instance::name%&7] %instance::teamColor%"

	method removeMember(p: player):
		remove {_p} from instance::members
		reset prefix of {_p}

	method getMembers(p: player) :: players:
		return instance::members

	method isMember(p: player) :: boolean:
		if instance::members contains {_p}:
			return true
		return false


```