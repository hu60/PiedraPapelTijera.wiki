function aleatorio(minimo, maximo)
{
    var numero = Math.floor( Math.random() * (maximo - minimo + 1) + minimo );
    return numero;
}

var a;
var b;

var matriz= new Array(3);
for (var i=0; i<matriz.length;i++) {
	matriz[i]= new Array(3);
};

matriz[0][0]="Empate";
matriz[0][1]="Ganó";
matriz[0][2]="Perdió";
matriz[1][0]="Perdió";
matriz[1][1]="Empate";
matriz[1][2]="Ganó";
matriz[2][0]="Ganó";
matriz[2][1]="Perdió";
matriz[2][2]="Empate";

var opcionUsuario = prompt("Que eliges\nPiedra: 0\nPapel: 1\nTijera: 2", 0);
var opcionMaquina = aleatorio(0,2);

document.write("la maquina elige: "+opcionMaquina);
document.write(" usted "+matriz[opcionUsuario][opcionMaquina]);
