## Prereq

JSOMR to MEI is deployed as a Rodan [Job Package](https://github.com/DDMAL/Rodan/wiki/Write-a-Rodan-job-package). Before installing, ensure that the latestest version of [`rodan-docker`](https://github.com/DDMAL/rodan-docker) has been cloned locally, built, and installed.

## Installing into rodan-docker

1. Clone this directory into `/path/to/rodan_docker/rodan/draft/JSOMR2MEI`
2. In `/path/to/rodan_docker/jobs.yml`, add the reference to rodan volumes like so:
``` python
    rodan:
      volumes:
       - "./rodan/draft/settings.py:/code/Rodan/rodan/settings.py"
       - "./rodan/draft/JSOMR2MEI:/code/Rodan/rodan/jobs/JSOMR2MEI"
```
3. Add this package path to the Rodan Job Package registration in the `settings.py` file. This should look something like the following
``` python
RODAN_JOB_PACKAGES = (
  "rodan.jobs.job1",
  "rodan.jobs.job2",
  ...,
  "rodan.jobs.JSOMR2MEI",
)
```

## Did it work?

Launch docker by running `docker-compose -f docker-compose.yml -f jobs.yml up`.

If the job was installed correctly, Rodan will automatically migrate the changes. Simply open up any workflow from any project, add a new job, and `JSOMR to MEI` should now be listed under jobs.
