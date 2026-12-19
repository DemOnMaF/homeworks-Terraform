# Домашнее задание к занятию "`Terraform`" - `Федоров Дмитрий`

### Задание

1. Установите Terraform на компьютерную систему (виртуальную или хостовую), используя лекцию или [инструкцию](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/install-cli). download: [hashicorp-releases.yandexcloud.net...terraform/](https://storage.yandexcloud.net/hc-releases/terraform/?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=YCAJEMDf6v-2QzhEWzeRT4aQM%2F20261212%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261212T214614Z&X-Amz-Expires=900&X-Amz-SignedHeaders=host&X-Amz-Signature=2fe8fbd50d5675360cca76ee0095fa2d39aff0580e9118eab7f364eb6aec1f99)
В связи с недоступностью ресурсов для загрузки Terraform на территории РФ, вы можете использовать зеркало из репозитория по [ссылке](https://gitverse.ru/netology/devops-materials).

<details>

<summary>Ответ</summary>

![image](img/01.png)


```bash
wget -qO- https://hashicorp-releases.yandexcloud.net/terraform/ | grep -o 'href="[^"]*"' | head -20  # Сначала проверить, какие версии доступны в каталоге

cd Downloads                              # Переходит в папку Downloads

wget https://hashicorp-releases.yandexcloud.net/terraform/1.16.0/terraform_1.16.0_linux_amd64.zip  # Скачивает архив Terraform версии 1.16.0 для Linux x86-64 с зеркала Yandex Cloud в текущую директорию

unzip terraform_1.16.0_linux_amd64.zip    # Распаковывает скачанный архив в текущую директорию.

which terraform                           # Показывает куда установлен Terraform обычно /usr/local/bin/terraform

sudo rm -rf /usr/local/bin/terraform           # Удаляет файл Terraform из системной директории /usr/local/bin/

sudo mv terraform /usr/local/bin/         # Перемещает распакованный бинарник terraform в системную директорию /usr/local/bin/

terraform --version                       # Проверка: запускает Terraform с флагом версии.

```
[Terraform Registry](https://registry.terraform.io/)

</details>


---

2. Повторите демо из лекции! документация провайдеров:    [library.tf/providers](https://library.tf/providers)