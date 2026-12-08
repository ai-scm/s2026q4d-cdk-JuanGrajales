# CDK Semilleros: Lambda y bucket S3 con "hola mundo"

Ejercicio práctico con **AWS CDK (TypeScript)**:

1. Seguir el tutorial oficial [Create your first AWS CDK app](https://docs.aws.amazon.com/cdk/v2/guide/hello-world.html), que define una Lambda.
2. Modificar el stack para que provisione un **bucket S3** y suba automáticamente un archivo `hola.txt` con el contenido `hola mundo`.

## Prerrequisitos

| Herramienta | Para qué |
|---|---|
| Node.js y npm | CDK en TypeScript corre sobre Node |
| AWS CLI v2 | Credenciales y verificación |
| AWS CDK CLI (`npm install -g aws-cdk`) | El comando `cdk` |
| Una cuenta de AWS con un usuario/rol con permisos de despliegue | Donde se crean los recursos |

## Conceptos clave

- **App**: el proyecto completo. Se define en `bin/`.
- **Stack**: unidad de despliegue; equivale a un stack de CloudFormation. Se define en `lib/`.
- **Construct**: cada recurso dentro de un stack (una Lambda, un bucket...).
- **CDK CLI vs. CDK Library**: la CLI (`aws-cdk`) es el comando `cdk`, global en la máquina. La librería (`aws-cdk-lib`) es el código que se importa y vive en `node_modules` de cada proyecto.
- **Bootstrap**: `cdk bootstrap` crea una sola vez por cuenta y región el stack `CDKToolkit`, con un bucket para los *assets* que CDK sube y los roles de IAM con los que despliega. Sin él, `cdk deploy` no funciona cuando hay assets.

### Comandos principales

| Comando | Qué hace |
|---|---|
| `cdk synth` | Ejecuta el código y genera la plantilla de CloudFormation. No toca AWS. |
| `cdk diff` | Compara el código con lo desplegado. |
| `cdk deploy` | Crea o actualiza los recursos en AWS. |
| `cdk destroy` | Elimina el stack y sus recursos. |

## Paso a paso

### 1. Credenciales

Con IAM Identity Center (SSO):

```bash
aws configure sso
aws sts get-caller-identity --profile <perfil>
```

Con un usuario IAM de una cuenta personal se usa `aws configure --profile <perfil>`. Las llaves viven solo en `~/.aws/` y nunca se suben al repositorio.

### 2. Bootstrap

```bash
npx cdk bootstrap --profile <perfil>
```

Si la cuenta ya está bootstrapeada, no se repite. CDK pide aprobar los roles de IAM que va a crear; conviene leer esa tabla antes de responder `y`.

### 3. Crear el proyecto

```bash
mkdir <nombre-del-proyecto> && cd <nombre-del-proyecto>
cdk init app --language typescript
```

Genera `bin/` (punto de entrada), `lib/` (el stack), `cdk.json`, `test/` y `package.json`.

### 4. Agregar la Lambda

En `lib/*-stack.ts`:

```ts
new lambda.Function(this, 'HelloWorldFunction', {
  runtime: lambda.Runtime.NODEJS_22_X,
  handler: 'index.handler',
  code: lambda.Code.fromInline(`
    exports.handler = async function (event) {
      return { statusCode: 200, body: 'Hello, World!' };
    };
  `),
});
```

`handler: 'index.handler'` significa "la función `handler` del archivo `index`". `Code.fromInline` incrusta el código en la plantilla, lo cual sirve para pruebas pequeñas.

> El tutorial oficial también expone la Lambda con una Function URL pública. Se omitió a propósito: abre un endpoint a internet y no hace falta para el ejercicio. La Lambda se invoca con la CLI.

### 5. Agregar el bucket y el archivo "hola mundo"

```ts
const bucket = new s3.Bucket(this, 'HolaMundoBucket', {
  removalPolicy: cdk.RemovalPolicy.DESTROY,
  autoDeleteObjects: true,
});

new s3deploy.BucketDeployment(this, 'DeployHolaMundo', {
  destinationBucket: bucket,
  sources: [s3deploy.Source.data('hola.txt', 'hola mundo')],
});
```

| Código | Efecto |
|---|---|
| `s3.Bucket` | Crea el bucket. Por defecto es privado y bloquea el acceso público. |
| `removalPolicy: DESTROY` | Con `cdk destroy` el bucket se elimina (por defecto se conservaría). |
| `autoDeleteObjects: true` | Vacía el bucket antes de borrarlo; S3 no deja borrar buckets con objetos. |
| `BucketDeployment` | Copia contenido al bucket en cada despliegue. |
| `Source.data('hola.txt', 'hola mundo')` | Define el archivo y su contenido directamente en el código. |

`BucketDeployment` y `autoDeleteObjects` crean por debajo Lambdas "ayudantes" (*custom resources*) y sus roles. Por eso la plantilla tiene más recursos de los que se escribieron.

### 6. Verificar y desplegar

```bash
npm run build
npx cdk synth --profile <perfil>
npx cdk deploy --profile <perfil>
```

Se desplegaron 15 recursos, todos en `CREATE_COMPLETE`, incluyendo el bucket, la Lambda `HelloWorldFunction` y el `Custom::CDKBucketDeployment`.

### 7. Comprobar el resultado

Nombre del bucket y contenido del archivo:

```bash
BUCKET=$(aws cloudformation describe-stack-resources \
  --stack-name <NombreDelStack> --profile <perfil> \
  --query "StackResources[?ResourceType=='AWS::S3::Bucket'].PhysicalResourceId" \
  --output text)
aws s3 cp s3://$BUCKET/hola.txt - --profile <perfil>
```

Salida: `hola mundo`

Invocar la Lambda:

```bash
aws lambda invoke --function-name <NombreDeLaFuncion> --profile <perfil> \
  --cli-binary-format raw-in-base64-out /dev/stdout
```

Salida: `{"statusCode":200,"body":"Hello, World!"}`

### 8. Limpiar

```bash
npx cdk destroy --profile <perfil>
```

Quedan sin borrar los grupos de logs de las Lambdas (tienen `Retain`) y el stack `CDKToolkit` del bootstrap.

## Problemas encontrados

Primero se intentó en una cuenta corporativa con el permission set `PowerUserAccess`. Falló:

- `cloudformation:DescribeStacks` y `ssm:GetParameter` estaban denegados.
- El rol no podía asumir los roles `cdk-hnb659fds-*` (`sts:AssumeRole`), que CDK usa para desplegar. Por eso `cdk diff` y `cdk deploy` no podían ejecutarse.

Era una restricción de la cuenta, no del código. `cdk synth` seguía funcionando porque no necesita permisos de AWS.

**Solución:** desplegar en una cuenta personal de AWS con un usuario IAM propio (no el usuario root). Ahí sí se ejecutó `cdk bootstrap`, `cdk deploy` y se verificó el resultado.

## Estado

Desplegado y verificado: el bucket contiene `hola.txt` con `hola mundo` y la Lambda responde con código 200. Después de la verificación se ejecutó `cdk destroy`.

## Estructura

```
bin/    punto de entrada de la app
lib/    stack con la Lambda, el bucket y el BucketDeployment
test/   pruebas de ejemplo
cdk.json
```
