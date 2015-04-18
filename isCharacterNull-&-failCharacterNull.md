[CharacterNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/characters/CharacterNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailNoMessage() {
		Character referenceNull = null;
		try
		{
			if(checker.isCharacterNull(this, referenceNull))
			{
				failer.failCharacterNull(this, "referenceNull");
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
	public void testObjectNullFailMessage() {
		Character referenceNull = null;
		try
		{
			if(checker.isCharacterNull(this, referenceNull))
			{
				failer.failCharacterNull(this, "referenceNull", "Extra info goes here");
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
	public void testObjectNotNullNoFail() {
		Character referenceNotNull = new Character((char)0);
		if(checker.isCharacterNull(this, referenceNotNull))
		{
			failer.failCharacterNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*CharacterNullTest.testObjectNullFailNoMessage: Character 'referenceNull'(null) is null.*

*CharacterNullTest.testObjectNullFailMessage: Character 'referenceNull'(null) is null. Extra info goes here.*