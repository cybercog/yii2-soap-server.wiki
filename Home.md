this is ApiController
<?php

namespace app\controllers;

use yii\web\Controller;

class ApiController extends Controller
{
    public function actions()
    {
        return [
            'hello' => [
                'class' => 'mongosoft\soapserver\Action',
            ],
        ];
    }

    /**
     * @param string $name Your name
     * @return string
     * @soap
     */
    public function getHello($name)
    {
        return 'Hello ' . $name;
    }

}

?>

	public function actionIndex()
	{
	$client = new SoapClient('http://localhost/webservice/web/index.php?r=api/hello');
    echo $client->getHello('GOOGLE');
	}


that is happen a problem; "echo $chient->getHello('GOOGLE')" BAD request, i think it for a long time but never solve,can you help me ?