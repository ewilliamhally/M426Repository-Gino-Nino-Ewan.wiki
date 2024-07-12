Doku hier
# Creating own docker images

Dockerfiles zum Projekt erstellen

Jedes dockerfile zuerst lokal testen

**Dockerfile frontend:**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/b58a7d7f-480d-4edb-bdce-3959ce33b7d0/Untitled.png)

**Dockerfile backend:**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/ca0f3422-7960-4a1b-9d29-f9f9abf38965/Untitled.png)

lokal die files getestet frontend

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/8d0e0141-3f89-4cca-b9af-9201f9930fb6/Untitled.png)

Resultat des tests

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/2b963782-2695-4469-9154-3ad0dac1d59d/Untitled.png)

lokal backend container testing

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/9d8f6293-3d3c-4a7b-a562-853c6a403916/Untitled.png)

**docker-compose.yml file**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/39deeec7-0f98-4a35-9868-94ed5bab88e2/Untitled.png)

resultat lokal von docker compose up

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/4403922f-9069-4c6b-a13c-7b0e772b83bb/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/93a52baf-f767-41c8-9682-25efd171cc03/Untitled.png)

**mit postman Verbindung zum backend getestet. Von hier werden die Daten geholt:**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/3c834552-897c-4b21-b21f-fdc1deb98bfc/Untitled.png)

# Auf Azure Container Registry hochladen

Azure CLI installation
anhand von dieser offiziellen Anleitung:
https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows?tabs=azure-cli

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/97ce1301-6a92-4642-bce3-1d4d4fc92593/Untitled.png)

Resource Gruppe auf Azure erstellt:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/a4e2fddf-8ba6-46d0-9fb8-92e6d41ca5da/Untitled.png)

Container Registry auf Azure erstellen

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/36790686-5cbd-49d6-8b59-cc3b314657f9/Untitled.png)

Angaben bei der Erstellung

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/7e5daef5-7682-4874-ba36-b6245e320569/Untitled.png)

Access zur Registry (Username & Passwort)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/c01869f4-8365-471a-8df3-73d83be0b209/Untitled.png)

Über CLI von Azure mit den Daten der Registry einloggen

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/7cbcfe40-bd75-4f5c-b58b-5be9d80e7350/Untitled.png)

mit docker images alle container anzeigen um die Image ID zu sehen und anhand der image ID einen tag erstellen

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/978e7d41-6325-45e1-a2f1-a2db914a75e8/Untitled.png)

jetzt dieses container image auf die Azure Container Registry pushen.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/f9f7466b-ea80-49f9-83f2-f8ad815bf3ad/Untitled.png)

Dieser Schritt wird für jeden Container wiederholt. So sehen dann die gepushten container aus.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/f92e666e-de6e-4e32-8b51-f6108aa4fdf9/Untitled.png)

Container als web app deployen

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/b8d675cd-bbe5-4a68-818e-3d6cec0ce6f9/Untitled.png)

Einstellungen den App service plan

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/402686f4-8b70-46cc-88a7-f5a36b21c5fb/Untitled.png)

Resultat deploy to web app

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/adc8fc9c-c386-4620-9907-6c188f7f1759/Untitled.png)

Einstellungen des web deployments

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/71cb38ae-a163-4fa5-b903-86697de00c05/Untitled.png)

Seite die unter https://cavuotiabschlussnge.azurewebsites.net/ aufrufbar ist unter dem Network Tab kann die Verbindung zur gehostet Umgebung gesehen werden(Jetzt deaktiviert wegen kösten).

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/39d731a0-28fb-46b5-8380-8c0ab885addd/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/19117aeb-7a2d-45e3-a292-d975a3c6a1e5/8910ced1-f7c9-49f8-a5af-5f5ddac4972b/Untitled.png)