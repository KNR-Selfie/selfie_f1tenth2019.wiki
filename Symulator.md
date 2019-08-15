# Jak uruchomić symulator z mpc?
1. Upewnij się, że posiadasz najnowszą wersję tego repozytorium oraz repozytorium z [symulatorem](https://github.com/KNR-Selfie/selfie_simulator).
2. Uruchom symulator:
``roslaunch selfie_race f1tenth_sim.launch``
3. Uruchom ``roslaunch selfie_launch selfie-simulator-base.launch  map_file:=/home/user/symulator.yaml path_file:=/home/jacob/symulator.pkl`` zamieniając ścieżkę na swoją własną. Pliki _symulator.yaml_, _symulator.pkl_ i _symulator.pgm_ możesz znaleźć w folderze _data_ w repozytorium [symulatora](https://github.com/KNR-Selfie/selfie_simulator).
3. Korzystając z trybu manualnego jedź pojazdem po trasie, aż do zlokalizowania go przez amcl.
4. Uruchom ``roslaunch selfie_launch race-sim-mpc.launch`` i przejdź do trybu autonomicznego. Mpc powinien zacząć działać. 