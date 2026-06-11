# Tp2_Control_2
Trabajo de control 2


clc;clear all; close all;

%syms Ra La j Km Ki Bm Va Tl
syms NUM DEN;
Ra= 1.0522002944051294 ;
La= 1.1050455179761307 ;
Ki= 10.52420787895219 ;
Jm= 2.004699007568337 ;
Bm= 0.5273735299363512 ;
Km= 0.09739802918189874 ;

A=[-Ra/La -Km/La 0;Ki/Jm -Bm/Jm 0;0 1 0];
B=[1/La 0;0 -1/Jm;0 0];
C=[0 0 1];
D=[0];

T = 60;
At = 1e-4;
Kiteracion=T/At;
t=linspace(0,T,Kiteracion);
sys = ss(A,B,C,D);

for i=1:Kiteracion
if t(i) < 15
    r = pi/2;
else
    r = -pi/2;
end
ref(i) = r;

AutVal=eig(A);
polos = poly(AutVal);

MatA= -3000*eye(3)  -8000*A -5000*A^2;
MatC = [B A*B A^2*B];
K = [0 0 1]*inv(MatC)*MatA;
disp(K)


end


u = [Vi Torq];
lsim(sys,u,t1)




