- fuzz anything in the url:
`python3 supertruder.py -p database/3digits.txt --threads 15 -f 200 -u "https://example.com/id=§" `

- fuzz anything in the url & output only the results:
`python3 supertruder.py -p database/3digits.txt --threads 15 -f 200 -u "https://example.com/id=§" -v 1 `

- fuzz anything in the url but preprocess your payload list with a **tamper** script that will force urlencoding:
`python3 supertruder.py -p database/3digits.txt --threads 15 -f 200 -u "https://example.com/id=§" --tamper urlEncode`

- fuzz anything in the url but preprocess your payload list with a **tamper** script that will force base 64 encoding:
`python3 supertruder.py -p database/3digits.txt --threads 15 -f 200 -u "https://example.com/id=§" --tamper base64`

- fuzz anything in the url but use a pattern (regex) to generate your payload list:
`python3 supertruder.py -R "\d{3}" -u "https://test.site/index.php?id=§" --threads 15 -f 200`

- Fuzz anything in the url with a distant payload file and remove all 50x responses:
`python3 supertruder.py -u "https://google.fr/§" -P https://raw.githubusercontent.com/danielmiessler/SecLists/master/Fuzzing/1-4_all_letters_a-z.txt --threads 20 -f n50x`

- Fuzz anything in the POST data, and don't select 404 & 302 responses:
`python3 supertruder.py -p database/3digits.txt --threads 15 -f n404,n302 -u "https://example.com/" -d "id=§"`

- Fuzz anything in the URL, and don't select 40x responses:
`python3 supertruder.py -p database/3digits.txt --threads 15 -f n40x -u "https://example.com/§" `

- Fuzz anything in the URL, and select only 50x responses:
`python3 supertruder.py -p database/3digits.txt --threads 15 -f 50x -u "https://example.com/§" `

- Fuzz a list of urls and save contents (useful in bughunting):
`python3 supertruder.py --threads 100 -p tests/mybugbountyprogram.urls -u "§" --ignoreBaseRequest --timeout 30 -o htmldump.html`

- Fuzz something and match EXACTLY the origin request:
`python3 supertruder.py --threads 20 -p database/payloads.txt -u "http://example.com/specialparameter=§" -b "mySpecialValue" --matchBaseRequest`

- Fuzz something and match responses with excluded content-length or matching values:
`python3 supertruder.py --threads 20 -p database/payloads.txt -u "http://example.com/lengthchanging=§" -l 2000,2300 -el 2250,2251`

- Fuzz something in the headers of the request:
`python3 supertruder.py --threads 30 -p database/3d.txt -u "https://google.fr/" -f n403,n404,n400 -H "IS-THIS-A-REAL-HEADER: §" -o reports/google_header_3digitspayload.html`

- Fuzz a list of urls but shuffle them before:
`python3 supertruder.py -t 10 --ignoreBaseRequest -u "§" -p /mnt/c/Users/sicarius/BugBounty/program1/urls_multiple_hosts -f n30x -q --shuffle`

The limit is pretty much your imagination...