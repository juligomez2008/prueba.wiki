Codigo

`from src.utilities.read_organization import Organization`
`from src.utilities.utils import Utils`
`from src.utilities.dynamodb import Dynamo`
`import os`

`class Controller():`

    `def __init__(self, cross_account_role, id_core_accounts, table_name):`
        `self.organization_accounts = Organization(cross_account_role)`
        `self._total_cuentas = self.organization_accounts.get_all_accounts()`
        `self._cuentas_core = self.organization_accounts.get_core_accounts(id_core_accounts)`
        `self.__dynamo = Dynamo(table_name)`
        `self.__cuentas_dynamo = self.__dynamo.scan_table()`
        `self._utils = Utils()`
        `self.__id_core = [x['Id'] for x in self._cuentas_core['Accounts']]`

    `def poblar_tabla(self, lista_cuentas):`
        `"""`
        `Llena la tabla de DynamoDB con las cuentas proporcionadas.`
        `"""`
        `for cuenta in lista_cuentas:`
            `env = self._utils.identificar_ambiente(cuenta, self.__id_core)`
            `self.__dynamo.put_item(cuenta, env)`
        `return True`

    `def crear_nuevas_cuentas(self, cuentas_nuevas):`
        `"""`
        `Crea nuevas cuentas en la tabla de DynamoDB basadas en las cuentas proporcionadas.`
        `"""`
        `for cuenta in cuentas_nuevas:`
            `for cuenta_org in self._total_cuentas:`
                `if cuenta_org['Name'] == cuenta[0]:`
                    `env = self._utils.identificar_ambiente(cuenta_org, self.__id_core)`
                    `self.__dynamo.put_item(cuenta_org, env)`

    `def actualizar_cuentas_eliminadas(self, cuentas_eliminadas):`
        `"""`
        `Actualiza el estado de las cuentas eliminadas en la tabla de DynamoDB.`
        `"""`
        `for cuenta in cuentas_eliminadas:`
            `for cuenta_dynamo in self.__cuentas_dynamo['Items']:`
                `if cuenta_dynamo['AccountName']['S'] == cuenta[0]:`
                    `if cuenta_dynamo['Status']['S'] == 'DELETED':`
                        `print("cuenta ya aparece eliminada" + str(cuenta))`
                    `else:`
                        `status = 'DELETED'`
                        `self.__dynamo.update_item({'Name': cuenta_dynamo['AccountName']['S'], 'Id': cuenta_dynamo['AccountId']['S']}, status)`

    `def actualizar_estado_cuentas(self, cuentas_existentes):`
        `"""`
        `Actualiza el estado de las cuentas existentes en la tabla de DynamoDB.`
        `"""`
        `for cuenta in cuentas_existentes:`
            `for cuenta_org in self._total_cuentas:`
                `if cuenta_org['Name'] == cuenta[0]:`
                    `status = cuenta_org['Status']`
                    `self.__dynamo.update_item({'Name': cuenta_org['Name'], 'Id': cuenta_org['Id']}, status)`

    `def homologar_datos(self):`
        `"""`
        `Homologa los datos entre la tabla de DynamoDB y las cuentas de la organización.`
        `"""`
        `dynamo = {}`
        `for element_dynamo in self.__cuentas_dynamo['Items']:`
            `dynamo.get(element_dynamo['AccountName']['S'])`
            `dynamo[element_dynamo['AccountName']['S']] = element_dynamo['AccountId']['S']`
        `cuentas_org = {}`
        `for element in self._total_cuentas:`
            `cuentas_org.get(element['Name'])`
            


