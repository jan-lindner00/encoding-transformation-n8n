ARG N8N_VERSION=2.4.6
FROM n8nio/runners:${N8N_VERSION}
USER root
RUN /opt/runners/task-runner-python/.venv/bin/python -c "import json; p='/etc/n8n-task-runners.json'; c=json.load(open(p)); [r['env-overrides'].update(N8N_RUNNERS_STDLIB_ALLOW='base64,unicodedata') for r in c['task-runners'] if r['runner-type']=='python']; json.dump(c, open(p,'w'), indent=2)"
USER runner