To change the personality of ports on Nexus 5k




Conf t

Slot X
Port x - x type fc

You then need to reload the module.

Conf t
	poweroff module N
	no poweroff module N
	end

