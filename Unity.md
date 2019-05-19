# Comunicación entre Android y Unity
Para enviar información desde Android a Unity, se utiliza el método UnitySendMessage(gameObject, method, arg), siendo sus tres argumentos strings. Es por ello que se decidió realizar las comunicaciones mediante JSON.

El caso de la comunicación de Unity a Android es similar. Primero debemos obtener una referencia al fragmento contenedor, usando:

`AndroidJavaClass fragmentClass = new AndroidJavaClass("apm.muei.distancenevermatters.fragments.UnityFragment");
 fragment = fragmentClass.GetStatic<AndroidJavaObject>("instance");`

A continuación podremos llamar a métodos del fragmento usando:

`fragment.Call(<method>, <args>)`

# Acceso a recursos (para trabajo futuro)

En este apartado detallaremos las distintas formas de acceder a los recursos para ser usados en unity:

## Recursos locales
Para la carga de recursos locales desde Android, como por ejemplo un plano, que puede estar guardado en el almacenamiento interno del dispositivo, hay que acceder mediante la ruta:  _"file:///" + Application.persistentDataPath + "//Archivo"_. Donde _Archivo_ sea el nombre del fichero que quieres cargar.  

A continuación voy a aportar un fragmento de código donde se accede a un recurso almacenado en local y se crea una textura 2D con él:

    public class pruebaPlanoAndroid : MonoBehaviour{
	    public GameObject ThePlane;

	    string url = "file:///" + Application.persistentDataPath + "//egypt_pyramids.jpg";
	    void Start(){
	        StartCoroutine(loadPlaneFromAndroid(url));
	    }

	    IEnumerator loadPlaneFromAndroid(string URL){

	        WWW www = new WWW(URL);
	        while (!www.isDone)
	        {
	            Debug.Log("Download image on progress" + www.progress);
	            yield return null;
	        }

	        if (!string.IsNullOrEmpty(www.error)){
	            Debug.Log("Download failed");
	        }
	        else{
	            Debug.Log("Download succes");
	            Texture2D texture = new Texture2D(1, 1);
	            www.LoadImageIntoTexture(texture);

	            ThePlane.GetComponent<Renderer>().material.SetTexture("_MainTex", texture);
	        }
	    }
	}

## Recursos en el backend
Para la carga de recursos desde el servidor, como por ejemplo un modelo, hay que acceder mediante la ruta:  _"https://distance-never-matters-backend.appspot.com/Archivo"_. Donde _Archivo_ sea el nombre del fichero que quieres cargar.  

A continuación voy a aportar un fragmento de código donde se accede a un Asset Bundle almacenado en el servidor y se instancia como un GameObject. Además el GameObject permanecerá desactivado hasta que no se detecte el target, esto para que el modelo no se muestre sin que esté el target visible.

    public class pruebaModelo : MonoBehaviour, ITrackableEventHandler{
    public GameObject empty;
    public GameObject newGameObject;
    public TrackableBehaviour mTrackableBehaviour;

	    void Start(){
	        string url = "https://distance-never-matters-backend.appspot.com/dragon";
	        StartCoroutine(GetAssetBundle(url));
	        if (mTrackableBehaviour){
	            mTrackableBehaviour.RegisterTrackableEventHandler(this);
	        }
	    }

	    IEnumerator GetAssetBundle(String url){
	        var uwr = UnityWebRequestAssetBundle.GetAssetBundle(url);
	        yield return uwr.SendWebRequest();

	        AssetBundle bundle = DownloadHandlerAssetBundle.GetContent(uwr);
	        var loadAsset = bundle.LoadAssetAsync<GameObject>("Dragon_Baked_Actions_fbx_7.4_binary");
	        yield return loadAsset;

	        newGameObject = Instantiate(loadAsset.asset, empty.transform.position, empty.transform.rotation) as GameObject;
	        newGameObject.transform.SetParent(empty.transform.parent);
	        newGameObject.gameObject.SetActive(false);
	    }

	    public void OnTrackableStateChanged(TrackableBehaviour.Status previousStatus, TrackableBehaviour.Status newStatus){
	        if (newStatus == TrackableBehaviour.Status.DETECTED ||
	            newStatus == TrackableBehaviour.Status.TRACKED ||
	            newStatus == TrackableBehaviour.Status.EXTENDED_TRACKED)
	        {
	            newGameObject.gameObject.SetActive(true);
	        }
	    }
	 }

