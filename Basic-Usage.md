# Push & Pop

## Make a Push & Pop

Your Pushed viewController must conform `TRTransition`(and you need add `var tr_transition: TRNavgationTransitionDelegate?`, you don't need set anything for this, I just use it to retain animation delegate object), bacause animation Object must be retain. About the project framwork you can view []().

Then just add code like this:     

```swift
navigationController?.tr_pushViewController(vc, method: .OMIN(keyView: view), completion: {
                print("Push finished.")
            })    
```

and just add code for your Pushed viewController:    

```swift
navigationController?.tr_popViewController({
            print("Pop finished.")
        })
 ```

If your have some question, you can clone this Repository read the code.

## Make a Present & Dismiss

