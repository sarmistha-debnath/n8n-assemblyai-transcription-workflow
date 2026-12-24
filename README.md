# n8n AssemblyAI transcription workflow

This n8n workflow sends an audio file to AssemblyAI, waits for the transcript and gives you the text. If the transcription fails it stops and shows the error.

![Workflow in the n8n editor](workflow-canvas.png)

I built this to learn how the AssemblyAI node works in n8n. The node starts the transcription but does not wait for it to finish, so the workflow waits and checks the status until the text is ready. AssemblyAI has a similar example in their n8n docs.

## Steps in the workflow

1. **Create a transcription** sends the audio URL to AssemblyAI and gets a transcript ID
2. **Wait** pauses for 10 seconds
3. **Get a transcription** uses the ID to check the transcript
4. **Still Processing?** goes back to Wait if the status is `queued` or `processing`
5. **Completed?** passes the transcript on if the status is `completed`
6. **Stop and Error** shows the AssemblyAI error if anything else comes back

## What you need

* n8n
* The [AssemblyAI node](https://github.com/gsharp-aai/n8n-nodes-assemblyai) installed in n8n
* An [AssemblyAI](https://www.assemblyai.com/) API key

## How to use it

1. Download [`assemblyai-transcribe-and-wait.json`](assemblyai-transcribe-and-wait.json)
2. Create a new workflow in n8n and import the file from the `...` menu
3. Select your AssemblyAI credential in both AssemblyAI nodes
4. Click **Execute**

It uses a sample recording from AssemblyAI so you can run it straight away. The transcript is in the `text` field on the **true** output of **Completed?**

To use your own audio, change the Audio URL in **Create a transcription**. The link has to open without a login.

To see the error handling, change the Audio URL to `https://assembly.ai/does-not-exist.mp3` and run it again.

## Limitations

* It keeps checking until AssemblyAI finishes. There is no maximum number of tries yet.
* I tested it on n8n 2.50.19. I have not tested it on n8n 3.

## Author

[Sarmistha Debnath](https://github.com/sarmistha-debnath)

MIT License
