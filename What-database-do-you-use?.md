The template use SQlite for run, adn SQlite in memory for test.

You can see the dev.py in Config:

# Normal
`DATABASES = {`
    `'default': {`
        `'ENGINE': 'django.db.backends.sqlite3',`
        `'NAME': str(os.path.join(BASE_DIR, "db.sqlite3"))`
    `}`
`}`

# Test
`if 'test' in sys.argv or 'test_coverage' in sys.argv:`
    `DATABASES['default']['ENGINE'] = 'django.db.backends.sqlite3'`

