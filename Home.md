# How to run the chat bot

## Log in to the VM
`$ ssh ...`

## fetch the lastest code
`$ git ...`

## rebuidl the story line and model
`$ cd workpsace/rasabot`

`$ python -m rasa_core.train -d domain.yml -s stories.md -o models/current/dialogue`

`$ python -m rasa_nlu.train -c nlu_config.yml --data nlu.md -o models --fixed_model_name nlu --project current --verbose`

## Run it
`$ ps -ef } grep 'python'`

`$ kill -9 ...`

`$ nohup python -m rasa_core_sdk.endpoint --actions actions &`

`$ nohup python -m rasa_utils.bot -d models/current/dialogue -u models/current/nlu --endpoints ./endpoints.yml  -p 5005 &`


