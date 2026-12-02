
[Prog] -> [stmt*]

[stmt] -> { [exit]
					{ [let]
					{ [scope]
					{ [if]
					{ [while]
					{ [assign]

[assign] -> [ident] = [expr]

[while] -> while ([expr]) {[scope]}

[if] -> if ([expr]) {[scope]} [[if_pred] | ε]

[if_pred] -> { [elif*]
						 { [else]

[elif] -> elif ([expr^+]) {[scope]}

[else] -> else {[scope]}

[scope] -> [stmt*]

[let] -> let [ident] = [expr]

[exit] -> exit [expr]

[expr] -> { [bin_op]
					{ [term]

[bin_op] -> { [expr] + [expr]
						{ [expr] - [expr]
						{ [expr] * [expr]
						{ [expr] / [expr]

[term] -> { [int_lit]
					{ [ident]
					{ [paren]

[int_lit] -> angka

[ident] -> identifier

[paren] -> [expr]
