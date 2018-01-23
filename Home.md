Welcome to the django-celery wiki!#
# 启动celery
` celery -A demo worker -l debug`

扫描任务
` celery -A demo beat -l debug --max-interval=10 #每十秒扫瞄任务`
