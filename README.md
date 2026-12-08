# Flask Multipage Website

[English](#english) | [Italiano](#italiano)

## English

A multipage Flask website exercise built by adapting a third-party template. It uses Jinja templates to display home, about, services, projects and contact pages, with CSS, JavaScript and image assets.

The contact form is a visual demonstration: it does not send messages or store submissions. Do not enter personal information.

### Run locally

Use Python 3.10 or later and an isolated environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m flask --app index run
```

Open the local address displayed by Flask. A `Procfile` for Gunicorn and a historical deployment configuration are included; deployment has not been tested.

### Origin and credits

The website was adapted from a template and originally stored in [Python3 Personal](https://github.com/jcmloiacono/Python3-Personal/tree/master/Codigos%20Apps%20/Web%20en%20Flask%20Agencia%20Viajes). The template retains its EWS footer credit. Review the applicable rights for the template and its media before reuse.

During separation, dependencies were updated, default debug mode was disabled, and the demonstration form was adjusted to prevent submission. These changes do not add a contact backend.

## Italiano

Un esercizio di sito multipagina con Flask realizzato adattando un template di terze parti. Usa template Jinja per mostrare le pagine iniziale, informazioni, servizi, progetti e contatti, con risorse CSS, JavaScript e immagini.

Il modulo contatti è una dimostrazione visiva: non invia messaggi e non salva i dati. Non inserire informazioni personali.

### Esecuzione locale

Usa Python 3.10 o successivo e un ambiente isolato:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m flask --app index run
```

Apri l'indirizzo locale mostrato da Flask. Sono inclusi un `Procfile` per Gunicorn e una configurazione storica di distribuzione; il deployment non è stato verificato.

### Origine e crediti

Il sito è stato adattato da un template e si trovava originariamente in [Python3 Personal](https://github.com/jcmloiacono/Python3-Personal/tree/master/Codigos%20Apps%20/Web%20en%20Flask%20Agencia%20Viajes). Il template conserva il credito EWS nel footer. Prima del riutilizzo verifica i diritti applicabili al template e ai contenuti multimediali.

Durante la separazione sono state aggiornate le dipendenze, disattivata la modalità debug predefinita e modificato il modulo dimostrativo per impedirne l'invio. Queste modifiche non aggiungono un backend per i contatti.
