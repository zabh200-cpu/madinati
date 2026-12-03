
extends CharacterBody3D

@export var speed: float = 5.0
@export var gravity: float = 20.0

@onready var camera = $SpringArm3D/Camera3D

func _physics_process(delta):
    var input_dir = Input.get_vector(
        "move_left",
        "move_right",
        "move_forward",
        "move_back"
    )

    var direction = Vector3(
        input_dir.x, 0, input_dir.y
    ).normalized()

    if direction:
        velocity.x = direction.x * speed
        velocity.z = direction.z * speed
    else:
        velocity.x = move_toward(velocity.x, 0, speed)
        velocity.z = move_toward(velocity.z, 0, speed)

    if not is_on_floor():
        velocity.y -= gravity * delta
    else:
        velocity.y = 0

    move_and_slide()
