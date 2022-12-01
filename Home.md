Welcome to the planet-builder-web wiki!

##Animation Factory

`
class AnimationFactory {

    public static CreateNumber(
        owner: any,
        property: string,
        onUpdateCallback: () => void
    ): (target: number, duration: number) => void {
        return (target: number, duration: number) => {
            let origin: number = owner[property];
            let t = 0;
            if (owner[property + "_animation"]) {
                globalMain.removeUpdateCallback(owner[property + "_animation"]);
            }
            let animationCB = () => {
                t += 1 / 60;
                let f = t / duration;
                if (f < 1) {
                    owner[property] = origin * (1 - f) + target * f;
                    if (onUpdateCallback) {
                        onUpdateCallback();
                    }
                }
                else {
                    owner[property] = target;
                    if (onUpdateCallback) {
                        onUpdateCallback();
                    }
                    globalMain.removeUpdateCallback(animationCB);
                    owner[property + "_animation"] = undefined;
                }
            }
            globalMain.addUpdateCallback(animationCB);
            owner[property + "_animation"] = animationCB;
        }
    }

    public static Create<T extends IAnimatable<T>>(
        property: T,
        onUpdateCallback: () => void
    ): (target: T, duration: number) => void {
        return (target: T, duration: number) => {
            let origin = property.clone();
            let t = 0;
            let animationCB = () => {
                t += 1 / 60;
                let f = t / duration;
                if (f < 1) {
                    origin.lerpToRef(target, f, property);
                    if (onUpdateCallback) {
                        onUpdateCallback();
                    }
                }
                else {
                    property.copyFrom(target);
                    if (onUpdateCallback) {
                        onUpdateCallback();
                    }
                    globalMain.removeUpdateCallback(animationCB);
                }
            }
            globalMain.addUpdateCallback(animationCB);
        }
    }
}
`