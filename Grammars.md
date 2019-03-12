* statement -> expr | var_assign | EnCasoA | EnCasoB | “ ”

* EnCasoA ->  ENCASO CuandoA SiNo FINENCASO SEMI

* EnCasoB -> ENCASO var CuandoC SiNo FINENCASO SEMI

* CuandoA -> CuandoB CuandoA | CuandoB

* CuandoB -> CUANDO Evaluation Entons

* CuandoC -> CuandoD CuandoC | CuandoD

* CuandoD -> CUANDO EvaluationB Entons

* Evaluation -> var Cond expr

* EvaluationB -> Cond expr

* Entons -> ENTONS LBRACK statement RBRACK

* SiNo -> SINO LBRACK statement RBRACK

* Cond -> EQ | GREATEREQ | LESSEREQ | GREATER | LESSER

* var_assign -> DECLARATION VAR ASSIGNATION expr SEMI 
                | DECLARATION VAR SEMI
* expr -> INT | VAR

* var -> VAR
