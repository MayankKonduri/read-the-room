# Read the Room

**A robot that checks if it is a good time to talk to you.**

A robot that greets everyone can be annoying. You may be in a hurry, busy with work, or talking to a friend.
Read the Room is a student research project at UT Austin. It helps a robot look at the situation first, and then decide to say hello, answer, wait, or stay quiet.

The robot is a BWIbot, a wheeled robot in the university's robotics building. The project is part of the Freshman Research Initiative (FRI).

**[See our final presentation slides (PDF)](docs/ReadTheRoom_slides.pdf)**

## Examples

| What is happening | What the robot should do |
|---|---|
| You stand nearby and look at it | Say hello |
| You ask it a question | Answer |
| You are in the middle of a sentence | Wait for you to finish |
| You walk past without looking at it | Stay quiet |
| You are talking to another person | Stay quiet |
| You are focused on your work | Stay quiet |
| You ignored it twice | Stop trying |

## How it works

1. **See and hear.** A camera and microphones measure how far away you are, if you face the robot, how you move, and how loud the room is.
2. **Describe the scene.** The robot turns this into a short text description. The AI model that decides gets this text, not the camera images.
3. **Decide.** The AI model scores the scene. For example: do you seem to want contact, and would speaking interrupt you? Then it picks an action.
4. **Check.** Fixed rules can stop the robot from speaking. For example, it does not greet anyone again within 30 seconds.
5. **Speak or stay quiet.** The robot says one short line out loud. If the AI model fails or takes too long, the robot stays quiet.

## What we found

We asked two questions. Can an AI model tell when it is polite to start a conversation, from only a short description of the scene? And can it decide fast enough?

**It made better choices than fixed rules.** We filmed seven hallway scenes with our robot, and the same seven with a robot that follows fixed rules about distance and where a person looks. 70 people took part. Each person watched only one of the two robots, and rated it from 1 to 7.

| Average rating | Our robot | Rule-based robot |
|---|---|---|
| Did the right thing | **6.1** | 4.3 |
| Good timing | **6.1** | 4.5 |
| Felt natural | **5.5** | 4.4 |
| Interrupted for no reason (lower is better) | **1.4** | 2.9 |

![Chart of average ratings for each scene. Our robot (Jev) scores higher in the four scenes where the two robots made different choices. The rule-based robot (Baseline) scores slightly higher in the three scenes where they made the same choice.](docs/study_ratings.jpg)

In the chart, "Jev" is our robot and "Baseline" is the rule-based robot.

Our robot did best when a glance or a short distance fooled the rules. For example, the rule-based robot greeted a person who was on a phone call. When both robots made the same choice, people liked the rule-based robot slightly more.

**It decides quickly.** Our AI model, called Jev, needs about 131 milliseconds to choose. That is about seven times faster than the large language model we compared it with. On the robot, a reply started about 1.9 seconds after the person stopped talking (the median of 8 replies).

**Limits.** People watched videos and did not meet the robot, and we filmed every scene in the same hallway.

The study used a newer version of the robot than the code in this copy. The newer code is on the [team's branches](https://github.com/S8leeJ/fri2_f26/branches).

## Try it without a robot

This demo gives the AI model 25 written scenes and shows what it decides for each one.
You need Python 3 and an API key (an access code for the AI service) from Google Gemini or Anthropic.

On Mac or Linux:

```bash
git clone https://github.com/MayankKonduri/read-the-room.git
cd read-the-room/conversation_initiator/mvp
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Open the new `.env` file and add your key. Then run one of these:

```bash
python3 mvp.py --provider gemini
python3 mvp.py --provider anthropic
```

There is also a [chat page](conversation_initiator/playground/README.md) that runs on your computer. You can change the scene, type to the robot, and see why it answered or stayed quiet.

## What is in this repository

| Folder | What it does |
|---|---|
| [`conversation_initiator`](conversation_initiator/README.md) | Decides if the robot should speak, and what it says |
| [`audio_signals_FRI_II`](audio_signals_FRI_II/README.md) | Listens: room noise, speech, and the words people say |
| [`hri_vision`](hri_vision/README.md) | Sees: where people are, how they move, and where they face |
| [`fusion`](fusion) | Puts sound and vision together into one message |
| [`location`](location/RUN_ON_FLEXO.md) | A guide to find the robot's position in the building |
| [`docs`](docs/llm_decision_layer.md) | The full design and the reasons for it |
| `follower_robot`, `nav_goals`, `spatial_transforms`, `spatial_utils` | Earlier class homework, not part of this study |

To run the project on the robot, see [Robot setup](ROBOT_SETUP.md).

## Team

Swathi Karthikeyan, Mayank Konduri, Jenna Lee, Arjun Rao, and Trisha Darure.

This is a copy of the team's repository, [S8leeJ/fri2_f26](https://github.com/S8leeJ/fri2_f26). The team's newest work is on the branches there. The project started from the class template of the [FRI Autonomous Robots](https://github.com/UT-Austin-FRI-Autonomous-Robots) group.
