/*
Special thank you to NFMynster for helping me with this script.
The purpose of this script is to make it as easy as possible for you
to be able to have a basic network connection. All you have to do is 
throw this on the Canvas, connect a couple buttons to call the 
methods and it will just work. ~ LordBailey
Created on April 30th 2020.
*/

using BeardedManStudios.Forge.Networking;
using BeardedManStudios.Forge.Networking.Unity;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class YOURSCRIPTSNAMEHERE : MonoBehaviour
{
    /// <summary>
    /// This is your network manager from your asset folder. Drag it in from the hiearchy!
    /// </summary>
    [SerializeField]
    private NetworkManager networkManager = null;

    [SerializeField]
    private string ipAddress = ""; // PUT YOUR IP HERE!
    [SerializeField]
    private string portNumber = ""; // PUT YOUR PORT HERE!!
    [SerializeField]
    private int maxPlayers = 64;


    /// <summary>
    /// the main networker for this entire application, like a socket.
    /// </summary>
    private NetWorker networker;



    void Start()
    {
        //Define the thread runner to use the main thread instance
        Rpc.MainThreadRunner = MainThreadManager.Instance;
    }

    /// <summary>
    /// Use this for button to start server
    /// </summary>

    public void StartServer()
    {
        // creating an instance of server with 64 slots
        networker = new UDPServer(maxPlayers);

        // connect server to desired ip/port and some magic from forge
        ((UDPServer)networker).Connect(ipAddress, ushort.Parse(portNumber));

        // connect server as client to server :P
        InitializeNetwork(networker);
    }

    /// <summary>
    /// Use this for button to connect to server (or as method to connect from other code).
    /// </summary>
    public void Connect()
    {
        // create an instance of client
        networker = new UDPClient();

        // connect server to client and also some magic from Forge
        ((UDPClient)networker).Connect(ipAddress, ushort.Parse(portNumber));

        //call the connected event
        InitializeNetwork(networker);
    }

    /// <summary>
    /// initialize the network manager and switch to game scene
    /// </summary>
    public void InitializeNetwork(NetWorker networker)
    {
        // Creating NetworkManager gameobject, add NetworkManager component to it.
        if (networkManager == null)
        {
            Debug.LogError("A network manager was not provided, aborting! Assign the network manager from the inspector!");
            return;
        }
        networkManager = Instantiate(networkManager);


        // Forge Magic to initilize NetworkManager
        networkManager.Initialize(networker);

        // only for server, change server scene (it takes next scene from build settings)
        // http://docs.forgepowered.com/SceneNavigation/loading-scenes/
        if (networker is IServer)
        {
            SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex + 1);
        }
    }

    /// <summary>
    /// needed to shutdown server when exit
    /// Editor (maybe build too) will hang up without it.
    /// </summary>

    private void OnApplicationQuit()
    {
        //Shutdown the Server
        networker.Disconnect(true);
    }
}