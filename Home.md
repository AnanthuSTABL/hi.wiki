(traytest) pi@traytester08:~/Tray-Tester $ python main.py 2>&1 | tee run.log
/home/pi/miniconda3/envs/traytest/lib/python3.10/site-packages/dash/dash.py:23: UserWarning: pkg_resources is deprecated as an API. See https://setuptools.pypa.io/en/latest/pkg_resources.html. The pkg_resources package is slated for removal as early as 2025-11-30. Refrain from using this package or pin to Setuptools<81.
  from pkg_resources import get_distribution, parse_version
Traceback (most recent call last):
  File "/home/pi/Tray-Tester/main.py", line 23, in <module>
    from utils.projects import Project, ModuleBatteryCombination
  File "/home/pi/Tray-Tester/utils/projects.py", line 2, in <module>
    from utils import aws_secrets
ImportError: cannot import name 'aws_secrets' from 'utils' (unknown location)

