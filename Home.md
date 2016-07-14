#Achieve

##Description

Achieve is a lightweight, and unobtrusive Achievement System for games and applications written in .NET, mono or monogame.

##Motivation

Achievements in games are a fact of life. Starting up a new game project and omitting the achievement system until the last minute may introduce bugs. Unfortunately most achievements won't be determined until the game is well under development.  

Achieve was designed for me, so I'll use the word "I" in the next section. What I needed for my games was an Achievement System that I could use without even defining all the achievements beforehand. What was desired was a way to issue messages "somewhere" that a 'jump' occurred, or the player died, or the player won a match, etc. I didn't know what was going to happen with all these events, or even if they were going to be used at all. I want the individual achievements to figure out what is needed.

One design criteria is that individual achievements must be able to filter the types of events they process. (See example below)

Although designed for my own purpose, I'm told that Achieve could be very useful to others. 

Achieve is designed to integrate into the development cycle at any point, but is very simple to use even in early prototypes.

##License

MIT. Use Achieve for whatever you want! 

I make no guarantees as to the fitness of this product however. Use at your own risk.

##Limitations

Achieve is designed for used locally and does not include anti-tampering features for online multi-player games. All anti-tampering and cryptographic operations on state data is in YOUR hands.  

##Dependencies

Achieve depends on MQLight as a message queue system. MQLight is also designed for games, but if it doesn't suit your fancy, feel free to use something else. (You will have to modify some code, but Achieve is very very short.)

##Installation

### Installation - Super Easy

Install the nuget package "Achieve" from within Visual Studio. 

### Installation - Really Easy

Alternatively, use the Nuget package manager console:

     > Install-Package Achieve

### Installation - Easy

Get the code and build it!

##Usage

Please see the example for usage details. I'll write an API document if there is need.

##Example


Examples are worth a thousand words, so here is the example taken verbatim from the Demo project:


    using Achieve;
    using MQLight;
    using Newtonsoft.Json;
    using System;
    using System.Collections.Generic;
    using System.Linq;

    namespace Demo
    {
        internal class Program
        {
            // the message sent by the playboard when the user gains points.
            private const long POINT_GAIN = 100;

            // unique achievement ids
            private const string ACHIEVEMENT_ID_REACH10POINTS = "{a unique id}";

            private const string ACHIEVEMENT_ID_WELCOME = "{another unique id}";

            private static void ConfigureAchievements()
            {
                // setup some achievements ...

                // trigger on POINT_GAIN message
                Achiever.Instance.Insert(ACHIEVEMENT_ID_REACH10POINTS, "Reach 10 points",
                    AchievementProcessors.ProcessAchievmentReach10Points, POINT_GAIN);

                // trigger on ANY message
                Achiever.Instance.Insert(ACHIEVEMENT_ID_WELCOME, "Welcome Message",
                    AchievementProcessors.ProcessWelcome, null);

                // ... load achievement state ...
                // See Main for example state loading/saving.
            }

            private static void PrintAchievementList()
            {
                foreach (var A in Achiever.Instance.Achievements)
                {
                    Console.WriteLine(A.Description + ", Completed " + A.Info.Completed +
                        ", SeenByUser " + A.Info.SeenByUser);
                }
                Console.WriteLine();
            }

            private static void Main(string[] args)
            {
                ConfigureAchievements();
                Console.WriteLine("Achievements before ...");
                PrintAchievementList();
                // user is playing the level ...
                // 20 Game Updates

                for (int i = 0; i < 20; i++)
                {
                    //Console.WriteLine("Iter: " + i);

                    // Update message queue EACH cycle to feed subscribers
                    MQ.Default.Update();

                    // .... process user io  ...

                    // user scored 2 points !, so tell the Achievement system ...
                    MQ.Default.Enqueue(0, Achiever.MESSAGE_QUEUE_ID, POINT_GAIN, (long)2);
                }
                MQ.Default.Update(); // Take care of remaining messages.
                Console.WriteLine("User notifications:");
                // user completed the level
                // update Achiever so that it processes all Achievements ...
                Achiever.Instance.Update();
                // otherwise , if the user failed, we 'might' want to get
                // rid of all the progress ...
                /// Achiever.Instance.PurgeUnprocessed();
                Console.WriteLine();
                Console.WriteLine("Achievements after ...");
                PrintAchievementList();

                // Example load/save Achievement state ...
                // do not save achievements while the user is actively playing.

                var state = Achiever.Instance.GetState().ToList();

                // using NewtonSoft JSON.NET as an example ...
                string SER = JsonConvert.SerializeObject(state);

                // load state from JSON string as an example ...
                var loaded = JsonConvert.DeserializeObject<List<AchievementSerializationInformation>>(SER);

                // Load achievement system.
                Achiever.Instance.LoadState(loaded);

                Console.ReadLine();
            }
        }

        /// <summary>
        /// Group Achievement processing in a single place.
        /// Could be a 'partial' class for convenience.
        /// </summary>
        public partial class AchievementProcessors
        {
            public static void ProcessWelcome(Achievement a, long t, object o)
            {
                a.Info.Completed = true;
                Console.WriteLine("Thank you for installing! You earned 50 gems!");
                // true in this case, but sometimes the user would have to
                // actually click on the achievement from a list.
                a.Info.SeenByUser = true;
            }

            public static void ProcessAchievmentReach10Points(Achievement a, long t, object o)
            {
                // set the count to 0 if not initialized.
                if (a.Info.Status == null)
                    a.Info.Status = (long)0;

                long? cur = (long?)a.Info.Status;
                long? newval = (long?)o;

                if (newval != null)
                    cur += newval;

                a.Info.Status = cur;

                if (cur >= 10)
                {
                    a.Info.Completed = true;
                    Console.WriteLine("Congrats!!!! You have reached 10 points!");
                    a.Info.SeenByUser = true;
                }
            }
        }
    }