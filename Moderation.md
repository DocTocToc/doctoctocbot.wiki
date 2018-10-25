## quick_reply_response

```
{'events':
  [{'type': 'message_create',
    'id': '1052712963415662598',
    'created_timestamp': '1539821303596',
    'message_create': {'target': {'recipient_id': '894923722557206529'},
                       'sender_id': '2548674752',
                       'message_data': {'text': 'Médecin',
                                        'entities': {'hashtags': [],
                                                     'symbols': [],
                                                     'user_mentions': [],
                                                     'urls': []},
                                                     'quick_reply_response': {'type': 'options',
                                                                              'metadata': 'external_id_1'}
}}},
```
* 'metadata' should correspond to database field name
* 'text' should correspond to language label

## Participation
* allow mods to leave definitively or for a given duration (break, holiday, etc)

## bot rules
* bot could follow back new followers by dispatching to a followback queue with random delay (0-30 s) and send a welcome DM with a link to bot rules