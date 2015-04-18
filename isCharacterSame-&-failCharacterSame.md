[CharacterSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/characters/CharacterSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailNoMessage() {
		Character referenceA = null;
		Character referenceB = null;
		try
		{
			if(checker.isCharacterSame(this, referenceA, referenceB))
			{
				failer.failCharacterSame(this, "referenceA", "referenceB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailMessage() {
		Character referenceA = new Character((char)1);
		Character referenceB = referenceA;
		try
		{
			if(checker.isCharacterSame(this, referenceA, referenceB))
			{
				failer.failCharacterSame(this, "referenceA", "referenceB", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testObjectSameNoFail() {
		Character referenceA = new Character((char)1);
		Character referenceB = new Character((char)1); // A & B not same reference, but they are equals 
		if(checker.isCharacterSame(this, referenceA, referenceB))
		{
			failer.failCharacterSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*CharacterSameTest.testObjectSameFailNoMessage: Character 'referenceA'(null) is same as Character 'referenceB'(null).*

*CharacterSameTest.testObjectSameFailMessage: Character 'referenceA'() is same as Character 'referenceB'(). Extra info goes here.*