# TP CORBA

### Generate Java stubs from IDL

```powershell
cd "${PWD}"
idlj -fall calc.idl -d src


cd src
javac -d . *.java eniso/*.java


java ServeurDeNom
```
