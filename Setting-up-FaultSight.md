The setup process for FaultSight should be relatively simple. If you run into any issues, let me know; I would be more than happy to help out.

Install the following packages:
-Numpy
-Sqlite3
-Flask

Place the `src` directory and `web.py` within the `analysis` directory in FlipIt. If you are missing the `analysis` directory, you can use one from the `example` directory in the FlipIt repository. For example, [this](https://github.com/aperson40/FlipIt/tree/master/examples/mpi/visualization/analysis) one.

3.) Run the following command:

python web.py
4.) Navigate to the following url:

http://127.0.0.1:5000/