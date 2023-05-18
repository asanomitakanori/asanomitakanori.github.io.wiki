Welcome to the asanomitakanori.github.io wiki!

デプロイコード
```
gcloud functions deploy chatgpt_bot \
--runtime=python39 \
--region=asia-northeast1 \
--trigger-http \
--env-vars-file=env.yml \
--allow-unauthenticated
```