# Mécanisme d'authentification

## Présentation

Le processus d'authentification est le même que celui implémenté dans l'application mobile. Ce processus est réalisé par le mécansime OpenID Connect (basé sur OAuth 2.0). À l'issu de cette authentification, l'utilisateur récupère deux jetons : un _Access Token_ et un _Refresh Token_ (cf. mécanisme OAuth 2.0).

Chaque ENT possède son propre service d'authentification SSO (Single Sign-On) compatible OpenID Connect. Il est donc nécessaire de déterminer l'adresse de ce serveur avant d'entamer le processus d'authentification. C'est pourquoi l'application mobile demande à l'utilisateur son établissement scolaire de rattachement.

## S'authentifier

Pour obtenir vos jetons, il vous est possible d'utiliser [scolengo-token](https://github.com/maelgangloff/scolengo-token). Des exécutables pour systèmes Windows et Linux sont disponibles dans la dernière [Release](https://github.com/maelgangloff/scolengo-token/releases/latest). Il est à noter que vous pouvez aussi récupérer ces jetons sans cet outil, en effectuant les requêtes adéquates.

Si l'authentification a réussi, [scolengo-token](https://github.com/maelgangloff/scolengo-token) vous renvoie un objet JSON contenant tout ce dont vous avez besoin pour de futures requêtes à l'API :
```json
{
  "tokenSet": {
    "access_token": "<access_token_here>",
    "id_token": "<id_token_here>",
    "refresh_token": "RT-<refresh_token_here>",
    "token_type": "bearer",
    "expires_at": 1234567890,
    "scope": "openid"
  },
  "school": {
    "id": "SKO-E-<school_id>",
    "type": "school",
    "attributes": {
      "name": "<school_name>",
      "addressLine1": "<school_address>",
      "addressLine2": null,
      "addressLine3": null,
      "zipCode": "<school_zip_code>",
      "city": "<school_city>",
      "country": "France",
      "homePageUrl": "<cas_login_url>",
      "emsCode": "<school_ems_code>",
      "emsOIDCWellKnownUrl": "<school_ems_oidc_well_known_url>"
    }
  }
}
```

Le `tokenSet` est l'objet contenant les jetons _Access Token_ et _Refresh Token_. Il renseigne aussi sur la date d'expiration de l'_Access Token_. Celui-ci devra être renouvelé en utilisant le _Refresh Token_.

Pour que l'API sache pour quel ENT la requête est destinée, il est nécessaire de préciser l'en-tête HTTP `X-Skolengo-Ems-Code`. C'est la raison pour laquelle l'objet `school` est aussi présent dans cet objet JSON. Pour certaines requêtes, l'identifiant de l'établissement doit aussi être présent dans l'en-tête HTTP `X-Skolengo-School-Id`.

Pour chaque requête nécessitant une authentification, le jeton _Access Token_ est présent dans l'en-tête `Authorization`. (_Bearer authentication_).

* * *

[Spécification OpenID Connect](https://openid.net/connect)
