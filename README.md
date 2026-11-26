# PROIECT_EX_APP_AI
Simulator CARLA + Dashboard tip Tesla

INTERPRETORUL PYTHON ESTE 3.12.10 CA SA SE POATA INSTALA CARLA IN PYTHON
------------------------------------------------------------------------------

LIBRARIILE NECESARE
--------------------------
pip install PyQt6 pyqtgraph numpy opencv-python Pillow scipy torch ultralytics shapely


INSTALARE CARLA IN PYTHON (AICI DEPINDE DE UNDE AVETI VOI LOCATIA DE LA CARLA, CA SA CONECTAM SIMULATORUL LA PROIECT)
--------------------------------------------------------------------------------------------------------------
pip install "E:\MASTER\SEMESTRUL 1\Aplicatii ale inteligentei artificiale\CURS T\PROIECT EXAMEN\CARLA_0.9.16\PythonAPI\carla\dist\carla-0.9.16-cp312-cp312-win_amd64.whl"


COMANDA SPAMARE TRAFIC SI PIETONI (AICI DEPINDE DE UNDE AVETI VOI LOCATIA DE LA CARLA, CA SA CONECTAM SIMULATORUL LA PROIECT)
---------------------------------------------------------------------------------------------------------------------
python "E:\MASTER\SEMESTRUL 1\Aplicatii ale inteligentei artificiale\CURS T\PROIECT EXAMEN\CARLA_0.9.16\PythonAPI\examples\generate_traffic.py" -n 20 -w 15
