# COCO App SDK for Java and Android

Coordinates, all at the same version:

<!-- coco-version -->1.2.0-alpha.30fb35f<!-- /coco-version -->

- buzz.getcoco:cococlientsdk-java
- buzz.getcoco:cocomediasdk-java
- buzz.getcoco:cococlientsdk-android
- buzz.getcoco:cocomediasdk-android

cococlientsdk-android depends on cococlientsdk-java. cocomediasdk-android depends on cocomediasdk-java.

Registry: https://maven.pkg.github.com/elear-solutions/cocoappsdk-java

Create your own classic personal access token with the read:packages scope and use it for local builds and CI. A public package on GitHub Packages still requires that token.

Gradle:

    repositories {
        maven {
            url = uri("https://maven.pkg.github.com/elear-solutions/cocoappsdk-java")
            credentials {
                username = System.getenv("GITHUB_ACTOR")
                password = System.getenv("GITHUB_TOKEN")
            }
        }
    }

For Maven, set a server in settings.xml whose id matches that repository. The username is your GitHub login and the password is the token.

Verify the published signatures with this public key:

<!-- public-key:start -->
-----BEGIN PGP PUBLIC KEY BLOCK-----

mQENBGSlsA0BCAC2Y9wuHCEdCCQCmNaa0Ebka9pufObAab4GBV0ifa6P2aRSc0RI
6iQzjFbd2gi9k1cstYEPNQup9ecmIAvS4M7BPgEsk29jqOJ8TvW6wLskjCe3xwlZ
l62ZqxZaIhdrZ/XSXG+q3VHthSPjDQBGuKT+WSH6PcFJDOGrZ6wvd24misKjR1ee
qbtCmdiQEuiQodM+XYc5JGJZK/6oaVL3AnnMPl7md38blFFhIwGdxgVLaBhtagvG
GM0bp3/7JHxcNt+jIiEzdhwTczYiOryzWCrJSgYW0oVU2CYD3bs28qMzsw6JJ3B/
KYJ3CWaiWlpiw/djjxPE2HjlXFXWWW0wORGFABEBAAG0Q0VsZWFyIFNvbHV0aW9u
cyAoR1BHIGtleSBmb3IgY29jbyBtb25vIHJlcG8pIDxtYWlsQGVsZWFyLnNvbHV0
aW9ucz6JAVcEEwEIAEECGwMFCwkIBwICIgIGFQoJCAsCBBYCAwECHgcCF4AWIQSX
Lkh+bbsYMB87NjIEHhYMLhQI+wUCaxlMEwUJCjYDBgAKCRAEHhYMLhQI+0FjB/4k
qNAOv1846KzVRU63xCTgFaxjlJNGQzb3iS9rb2UUk/0N+tpNTa/SAeWuXQEa1lPX
V1EtpWlOyeswHV5z/L0w0EWqoNCWMui57FB7dK+16q94UWpB83C5QwZ8AhcBtnJB
5oyWaYWNCsrKfvqivT16xV+/hWi6RHL2B395jgPargabiucqFhx+0RsaSGpvs3RE
x3xLwOk0LHHnWGadc0NHE+VDtxH4lsnB9fyHYMTxOTw7BiPibwQgTp/X9fHYLmDi
F2/Ub2xJZUr4zE0tujGqhATvR8Qf8MJDGIYT3qbtezYtAjjN5Ya3kyxKn32oLn4n
gLNOXQsszMPwQNb/irDGuQENBGSlsA0BCADKsG5CoXhC5qAgaoRvY6LeQRX1hn7y
yuy+/HiBExWLogizoQ93pR9/F8zN31P9rcv6awyNVxD5qFNrn+0NqX7lFX/N+27F
0d6/tj1Po8n9HPoUN9bttyqZ9G6b4D24jrMuZGoC7+v50FfHEpGbxV2QgckTq3rt
z0PH6UhnEzZAbFsdb5kRzsSWxHgFYe5ISZybGuPlJj5/p/t8iiuLEiPRIgygjPLK
piz/c5kkEVI80IL2n1vloQ4DvAT01BV2lqBBCCXBlzcorLGKhR6Cmf6X5gqS75jl
X7M4UyhzbnzoqiII8XT+afx5r/5KaaBHKxX6x4MuWZa7K7kS0ECn+xjXABEBAAGJ
ATwEGAEIACYWIQSXLkh+bbsYMB87NjIEHhYMLhQI+wUCZKWwDQIbDAUJA8JnAAAK
CRAEHhYMLhQI+5gzCAChUajYf8DAGn5G+/sc6Mgw+vglu25NupaHiJWNTYY56Dte
BhkLXgLnBzjTTJfaN0Rou6FoBCNBKj3ueJqYJy2O0/lc0mmCbmusmf5VFJ9GgrO6
urplu1JVIyC+HrgPzjn8O9LiqWtoerTu//nAchRHYbLoWgtjrJj1440duevBu3Jh
IxtUzgjCi5ovSe9hTtg1a4lBJCH5/rz67EMIVIcSbDWfQCnDc1EW6iigmYyS7TuX
2QsVsE+kwKbrEI+KH15qQZfyCIq9FEzbqfbFRcTLKl50JPztwhmFw8HjI/UsTpgF
Hfze5uUtkdNPgqRTC+nEE+17wFypJbx4hLSl3gmv
=cAGA
-----END PGP PUBLIC KEY BLOCK-----
<!-- public-key:end -->
