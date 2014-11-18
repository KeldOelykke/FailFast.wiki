[StringSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringSameFailNoMessage() {
		String referenceA = null;
		String referenceB = null;
		try
		{
			if(checker.isStringSame(this, referenceA, referenceB))
			{
				failer.failStringSame(this, "referenceA", "referenceB");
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
	public void testStringSameFailMessage() {
		String referenceA = "a";
		String referenceB = "a";
		try
		{
			if(checker.isStringSame(this, referenceA, referenceB))
			{
				failer.failStringSame(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testStringSameNoFail() {
		String referenceA = "a";
		String referenceB = "b";
		if(checker.isStringSame(this, referenceA, referenceB))
		{
			failer.failStringSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringSameTest.testStringSameFailMessage: String 'referenceA'(a) is same as String 'referenceB'(a). Extra info goes here.*

*StringSameTest.testStringSameFailNoMessage: String 'referenceA'(null) is same as String 'referenceB'(null).*

